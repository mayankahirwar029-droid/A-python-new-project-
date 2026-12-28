
import pygame
import random
import math
import json
import os
import sys

pygame.init()

# ==========================================
#          ULTIMATE STREET RACER
#              MOBILE VERSION
# ==========================================

W, H = 480, 800

screen = pygame.display.set_mode((W, H))
pygame.display.set_caption("Ultimate Street Racer")
clock = pygame.time.Clock()

# COLORS
WHITE = (255, 255, 255)
BLACK = (8, 10, 18)
CYAN = (0, 220, 255)
BLUE = (30, 100, 255)
RED = (255, 55, 65)
YELLOW = (255, 220, 30)
GREEN = (20, 230, 130)
GRAY = (90, 95, 110)
DARK = (24, 30, 43)
PURPLE = (160, 90, 255)
ROAD = (45, 48, 58)

FONT = pygame.font.SysFont("arial", 24, bold=True)
SMALL = pygame.font.SysFont("arial", 17, bold=True)
BIG = pygame.font.SysFont("arial", 42, bold=True)

SAVE_FILE = "racing_highscore.json"

# ==========================================
#              HIGH SCORE
# ==========================================

def load_score():
    try:
        with open(SAVE_FILE, "r") as f:
            data = json.load(f)
            return int(data.get("highscore", 0))
    except:
        return 0


highscore = load_score()


def save_score(score):
    global highscore

    highscore = max(highscore, int(score))

    try:
        with open(SAVE_FILE, "w") as f:
            json.dump({"highscore": highscore}, f)
    except:
        pass


# ==========================================
#              DRAW HELPERS
# ==========================================

def draw_text(msg, x, y, font=FONT, color=WHITE):
    image = font.render(str(msg), True, color)
    rect = image.get_rect(center=(int(x), int(y)))
    screen.blit(image, rect)


def button(msg, rect, color):
    pygame.draw.rect(
        screen, color, rect, border_radius=13
    )
    pygame.draw.rect(
        screen, WHITE, rect, 2, border_radius=13
    )
    draw_text(msg, rect.centerx, rect.centery, SMALL)


# ==========================================
#              ROAD SYSTEM
# ==========================================

HORIZON = 180
ROAD_TOP = 65
ROAD_BOTTOM = 440


def road_width(y):
    t = (y - HORIZON) / (H - HORIZON)
    t = max(0, min(1, t))

    return ROAD_TOP + (ROAD_BOTTOM - ROAD_TOP) * t


def road_center(y):
    return W // 2 + int(12 * math.sin(y / 180))


def road_x(lane, y):
    width = road_width(y)
    center = road_center(y)

    return center + lane * width / 3


def draw_road(offset):

    screen.fill((65, 155, 90))

    # Sky
    pygame.draw.rect(
        screen, (22, 55, 100),
        (0, 0, W, HORIZON)
    )

    # Sun
    pygame.draw.circle(
        screen, YELLOW, (385, 80), 32
    )

    # Mountains
    pygame.draw.polygon(
        screen, (45, 70, 90),
        [
            (0, 180),
            (95, 95),
            (170, 180),
            (270, 105),
            (390, 180),
            (480, 125),
            (480, 200),
            (0, 200)
        ]
    )

    # Road border
    points = [
        (road_center(HORIZON) - ROAD_TOP, HORIZON),
        (road_center(HORIZON) + ROAD_TOP, HORIZON),
        (road_center(H) + ROAD_BOTTOM, H),
        (road_center(H) - ROAD_BOTTOM, H)
    ]

    pygame.draw.polygon(
        screen, (225, 225, 210), points
    )

    # Road surface
    road_points = [
        (road_center(HORIZON) - ROAD_TOP + 8, HORIZON),
        (road_center(HORIZON) + ROAD_TOP - 8, HORIZON),
        (road_center(H) + ROAD_BOTTOM - 8, H),
        (road_center(H) - ROAD_BOTTOM + 8, H)
    ]

    pygame.draw.polygon(
        screen, ROAD, road_points
    )

    # Moving lane markings
    for lane in [-1, 1]:

        for i in range(12):

            z = (i / 12 + offset) % 1

            z2 = min(1, z + 0.035)

            y1 = HORIZON + int(
                z * z * (H - HORIZON)
            )

            y2 = HORIZON + int(
                z2 * z2 * (H - HORIZON)
            )

            x1 = road_x(lane, y1)
            x2 = road_x(lane, y2)

            line_width = max(2, int(1 + z * 6))

            pygame.draw.line(
                screen, WHITE,
                (int(x1), y1),
                (int(x2), y2),
                line_width
            )

    # Red and white road edges
    for side in [-1, 1]:

        for i in range(12):

            z = (i / 12 + offset) % 1

            y1 = HORIZON + int(
                z * z * (H - HORIZON)
            )

            y2 = min(
                H,
                y1 + max(3, int(12 * z))
            )

            x1 = road_center(y1) + side * road_width(y1)
            x2 = road_center(y2) + side * road_width(y2)

            color = RED if i % 2 == 0 else WHITE

            pygame.draw.line(
                screen, color,
                (int(x1), y1),
                (int(x2), y2),
                max(2, int(z * 10))
            )


# ==========================================
#                CAR DRAWING
# ==========================================

def draw_car(x, y, scale, color, player=False):

    width = max(5, int(35 * scale))
    height = max(8, int(65 * scale))

    x = int(x)
    y = int(y)

    # Shadow
    pygame.draw.ellipse(
        screen, (20, 20, 20),
        (
            x - width // 2,
            y - height // 2 + height // 3,
            width,
            max(3, height // 3)
        )
    )

    # Body
    body = [
        (x - width // 2, y + height // 2),
        (x - width // 2 + width // 6, y - height // 3),
        (x - width // 3, y - height // 2),
        (x + width // 3, y - height // 2),
        (x + width // 2 - width // 6, y - height // 3),
        (x + width // 2, y + height // 2)
    ]

    pygame.draw.polygon(screen, color, body)

    # Windows
    pygame.draw.polygon(
        screen, (45, 90, 125),
        [
            (x - width // 3, y - height // 5),
            (x - width // 4, y - height // 2 + 3),
            (x + width // 4, y - height // 2 + 3),
            (x + width // 3, y - height // 5)
        ]
    )

    # Lights
    light = YELLOW if player else RED

    pygame.draw.rect(
        screen, light,
        (
            x - width // 2 + 2,
            y + height // 3,
            max(2, width // 5),
            max(2, height // 8)
        )
    )

    pygame.draw.rect(
        screen, light,
        (
            x + width // 2 - width // 5 - 2,
            y + height // 3,
            max(2, width // 5),
            max(2, height // 8)
        )
    )

    # Player center stripe
    if player:
        pygame.draw.line(
            screen, WHITE,
            (x, y - height // 2),
            (x, y + height // 2),
            2
        )


# ==========================================
#                TRAFFIC SYSTEM
# ==========================================

class Traffic:

    def __init__(self):

        self.lane = random.choice([-1, 0, 1])

        # Cars start far away
        self.z = random.uniform(0.02, 0.10)

        self.color = random.choice([
            RED,
            BLUE,
            YELLOW,
            GREEN,
            PURPLE,
            WHITE
        ])

        # Slower traffic cars
        self.speed = random.uniform(0.55, 0.85)

    def update(self, speed, dt):

        # Slower and smoother traffic movement
        movement = (
            (speed / 110)
            * self.speed
            * 0.0015
            * dt
        )

        self.z += movement

    def draw(self):

        y = HORIZON + int(
            self.z * self.z * (H - HORIZON)
        )

        x = road_x(self.lane, y)

        scale = 0.25 + self.z * 1.15

        draw_car(x, y, scale, self.color)


# ==========================================
#                GAME SETUP
# ==========================================

def start_game():

    return {
        "lane": 0.0,
        "target": 0.0,

        "traffic": [],

        "score": 0,

        "speed": 110,

        "nitro": 100,

        "road_offset": 0.0,

        "spawn": 0,

        "paused": False
    }


game = start_game()

state = "menu"

# Mobile buttons
LEFT = pygame.Rect(15, 690, 105, 75)
RIGHT = pygame.Rect(135, 690, 105, 75)
NITRO = pygame.Rect(340, 680, 125, 85)
PAUSE = pygame.Rect(370, 20, 95, 45)

# ==========================================
#              TOUCH CONTROLS
# ==========================================

mouse_down = False
mouse_pos = (0, 0)

fingers = {}

# New button press positions
pressed_points = []


def get_points():

    points = list(fingers.values())

    if mouse_down:
        points.append(mouse_pos)

    return points


# ==========================================
#                 MAIN LOOP
# ==========================================

running = True

while running:

    dt = min(clock.tick(60) / 16.67, 2.0)

    pressed_points = []

    # --------------------------------------
    # EVENTS
    # --------------------------------------

    for event in pygame.event.get():

        if event.type == pygame.QUIT:
            running = False

        elif event.type == pygame.MOUSEBUTTONDOWN:

            mouse_down = True
            mouse_pos = event.pos
            pressed_points.append(event.pos)

        elif event.type == pygame.MOUSEBUTTONUP:

            mouse_down = False

        elif event.type == pygame.MOUSEMOTION:

            mouse_pos = event.pos

        elif event.type == pygame.FINGERDOWN:

            pos = (
                int(event.x * W),
                int(event.y * H)
            )

            fingers[event.finger_id] = pos
            pressed_points.append(pos)

        elif event.type == pygame.FINGERMOTION:

            fingers[event.finger_id] = (
                int(event.x * W),
                int(event.y * H)
            )

        elif event.type == pygame.FINGERUP:

            fingers.pop(event.finger_id, None)

        elif event.type == pygame.KEYDOWN:

            if event.key == pygame.K_ESCAPE:

                if state == "playing":
                    game["paused"] = not game["paused"]

                else:
                    running = False

            if state == "playing":

                if event.key in (
                    pygame.K_LEFT,
                    pygame.K_a
                ):
                    game["target"] = max(
                        -1, game["target"] - 1
                    )

                if event.key in (
                    pygame.K_RIGHT,
                    pygame.K_d
                ):
                    game["target"] = min(
                        1, game["target"] + 1
                    )

    points = get_points()

    keys = pygame.key.get_pressed()

    # ======================================
    #                  MENU
    # ======================================

    if state == "menu":

        draw_road(0)

        draw_text(
            "ULTIMATE",
            W // 2, 220,
            BIG, CYAN
        )

        draw_text(
            "STREET RACER",
            W // 2, 270,
            BIG, WHITE
        )

        draw_car(
            W // 2, 430,
            1.5, RED, True
        )

        start_rect = pygame.Rect(
            65, 550, 350, 75
        )

        button(
            "START RACING",
            start_rect,
            BLUE
        )

        draw_text(
            "HIGH SCORE: " + str(highscore),
            W // 2, 670,
            SMALL, YELLOW
        )

        draw_text(
            "3D STYLE MOBILE EDITION",
            W // 2, 730,
            SMALL, WHITE
        )

        if any(
            start_rect.collidepoint(p)
            for p in pressed_points
        ):

            game = start_game()
            state = "playing"

            fingers.clear()
            mouse_down = False

    # ======================================
    #                 GAMEPLAY
    # ======================================

    elif state == "playing":

        # Pause button
        if any(
            PAUSE.collidepoint(p)
            for p in pressed_points
        ):
            game["paused"] = not game["paused"]

        if not game["paused"]:

            left = any(
                LEFT.collidepoint(p)
                for p in points
            )

            right = any(
                RIGHT.collidepoint(p)
                for p in points
            )

            nitro = any(
                NITRO.collidepoint(p)
                for p in points
            )

            # Keyboard
            if keys[pygame.K_LEFT] or keys[pygame.K_a]:
                left = True

            if keys[pygame.K_RIGHT] or keys[pygame.K_d]:
                right = True

            if keys[pygame.K_SPACE]:
                nitro = True

            # Steering
            if left and not right:

                game["target"] = max(
                    -1,
                    game["target"] - 0.045 * dt
                )

            if right and not left:

                game["target"] = min(
                    1,
                    game["target"] + 0.045 * dt
                )

            # Smooth car movement
            game["lane"] += (
                game["target"] - game["lane"]
            ) * 0.16 * dt

            # Nitro system
            if nitro and game["nitro"] > 0:

                game["speed"] = 210

                game["nitro"] = max(
                    0,
                    game["nitro"] - 0.8 * dt
                )

            else:

                game["speed"] = min(
                    150,
                    game["speed"] + 0.5 * dt
                )

                game["nitro"] = min(
                    100,
                    game["nitro"] + 0.18 * dt
                )

            # Road movement
            game["road_offset"] = (
                game["road_offset"]
                + game["speed"] * 0.0004 * dt
            ) % 1

            # Traffic spawning
            game["spawn"] += dt

            spawn_time = max(
                55,
                85 - int(game["score"] // 100)
            )

            if game["spawn"] >= spawn_time:

                game["traffic"].append(Traffic())

                game["spawn"] = 0

            # Player position
            player_y = 680

            player_x = road_x(
                game["lane"],
                player_y
            )

            # Traffic movement and collision
            for car in game["traffic"][:]:

                car.update(
                    game["speed"],
                    dt
                )

                y = HORIZON + int(
                    car.z * car.z * (H - HORIZON)
                )

                x = road_x(
                    car.lane,
                    y
                )

                # Passed the player
                if car.z >= 1:

                    game["traffic"].remove(car)

                    game["score"] += 10

                    continue

                # Collision
                if (
                    y > 625
                    and abs(x - player_x) < 43
                    and abs(car.lane - game["lane"]) < 0.55
                ):

                    save_score(game["score"])

                    state = "gameover"

                    break

            # Score
            game["score"] += 0.05 * dt

        # ==================================
        #              DRAW GAME
        # ==================================

        draw_road(game["road_offset"])

        # Traffic cars
        for car in game["traffic"]:
            car.draw()

        # Player car
        player_x = road_x(
            game["lane"],
            680
        )

        draw_car(
            player_x,
            680,
            1.55,
            RED,
            True
        )

        # HUD
        draw_text(
            "RACING",
            90, 35,
            FONT, CYAN
        )

        draw_text(
            "SCORE: " + str(int(game["score"])),
            110, 85,
            SMALL, YELLOW
        )

        draw_text(
            "SPEED: " + str(int(game["speed"])) + " KM/H",
            340, 85,
            SMALL, WHITE
        )

        # Nitro bar
        pygame.draw.rect(
            screen, DARK,
            (275, 115, 180, 15),
            border_radius=7
        )

        pygame.draw.rect(
            screen, CYAN,
            (
                275,
                115,
                int(180 * game["nitro"] / 100),
                15
            ),
            border_radius=7
        )

        draw_text(
            "NITRO",
            235, 122,
            SMALL, WHITE
        )

        # Controls
        button("LEFT", LEFT, BLUE)
        button("RIGHT", RIGHT, BLUE)
        button("NITRO", NITRO, PURPLE)
        button("PAUSE", PAUSE, DARK)

        # Pause screen
        if game["paused"]:

            pygame.draw.rect(
                screen, DARK,
                (45, 300, 390, 180),
                border_radius=20
            )

            draw_text(
                "PAUSED",
                W // 2, 355,
                BIG, YELLOW
            )

            draw_text(
                "Press ESC or PAUSE to Resume",
                W // 2, 425,
                SMALL, WHITE
            )

    # ======================================
    #                GAME OVER
    # ======================================

    elif state == "gameover":

        draw_road(0)

        draw_text(
            "RACE OVER",
            W // 2, 250,
            BIG, RED
        )

        draw_text(
            "YOUR SCORE: " + str(int(game["score"])),
            W // 2, 350,
            FONT, YELLOW
        )

        draw_text(
            "BEST SCORE: " + str(highscore),
            W // 2, 410,
            FONT, CYAN
        )

        restart = pygame.Rect(
            65, 520, 350, 70
        )

        menu_btn = pygame.Rect(
            65, 620, 350, 70
        )

        button(
            "RESTART RACE",
            restart,
            GREEN
        )

        button(
            "MAIN MENU",
            menu_btn,
            BLUE
        )

        if any(
            restart.collidepoint(p)
            for p in pressed_points
        ):

            game = start_game()
            state = "playing"

            fingers.clear()
            mouse_down = False

        elif any(
            menu_btn.collidepoint(p)
            for p in pressed_points
        ):

            state = "menu"

            fingers.clear()
            mouse_down = False

    # ======================================
    #                UPDATE
    # ======================================

    pygame.display.flip()


# ==========================================
#                EXIT GAME
# ==========================================

pygame.quit()
sys.exit() 
