import pygame
import random
import math
import sys
import os

# Inisialisasi Pygame
pygame.init()

# Pengaturan Layar (Format Vertikal 9:16)
WIDTH, HEIGHT = 540, 960
GROUND_Y = HEIGHT - 140
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Catch the Fireflies and Answer!")
clock = pygame.time.Clock()

# Warna
GRASS_DARK = (12, 38, 20)
FLOWER_COLORS = [(255, 105, 180), (255, 215, 0), (238, 130, 238),
                 (0, 206, 209), (255, 140, 60), (235, 235, 255)]
FIREFLY_CORE = (255, 255, 180)
FIREFLY_GLOW = (200, 230, 40)
WHITE = (255, 255, 255)
GOLD = (255, 215, 0)
BUTTON_COLOR = (46, 139, 87)
BUTTON_HOVER = (60, 179, 113)
PANEL_BG = (20, 30, 55)
NET_COLOR = (225, 232, 245)
HANDLE_COLOR = (120, 75, 30)

# ---------------------------------------------------------------
# Font. Letakkan file "BerkshireSwash-Regular.ttf" sefolder dengan script ini
# (unduh gratis di Google Fonts). Jika tidak ada, dipakai font cadangan.
# ---------------------------------------------------------------
BASE_DIR = os.path.dirname(os.path.abspath(__file__))
FONT_PATH = os.path.join(BASE_DIR, "BerkshireSwash-Regular.ttf")


def load_title_font(size):
    try:
        return pygame.font.Font(FONT_PATH, size)
    except (FileNotFoundError, OSError):
        print("Font BerkshireSwash-Regular.ttf tidak ditemukan, memakai font cadangan.")
        return pygame.font.SysFont("Georgia", size, bold=True)


font_logo = load_title_font(46)
font_title = load_title_font(34)
font_btn = pygame.font.SysFont("Arial", 24, bold=True)
font_question = pygame.font.SysFont("Arial", 20, bold=True)
font_option = pygame.font.SysFont("Arial", 18)
font_hud = pygame.font.SysFont("Arial", 18, bold=True)

# Bank Soal
QUESTIONS = [
    {"q": "Planet manakah yang paling dekat dengan Matahari?", "options": ["A. Venus", "B. Merkurius", "C. Bumi", "D. Mars"], "answer": 1},
    {"q": "Hewan apa yang memiliki belalai panjang dan telinga lebar?", "options": ["A. Jerapah", "B. Badak", "C. Gajah", "D. Kuda Nil"], "answer": 2},
    {"q": "Apa warna bendera negara Indonesia?", "options": ["A. Merah Putih", "B. Putih Merah", "C. Merah Biru", "D. Putih Biru"], "answer": 0},
    {"q": "Berapa jumlah kaki yang dimiliki oleh seekor laba-laba?", "options": ["A. 6 kaki", "B. 10 kaki", "C. 4 kaki", "D. 8 kaki"], "answer": 3},
    {"q": "Tumbuhan membuat makanannya sendiri dengan bantuan sinar matahari disebut...", "options": ["A. Respirasi", "B. Fotosintesis", "C. Adaptasi", "D. Metamorfosis"], "answer": 1},
    {"q": "Ibukota negara Indonesia saat ini adalah...", "options": ["A. Surabaya", "B. Bandung", "C. Jakarta", "D. Medan"], "answer": 2},
    {"q": "Alat pernapasan utama pada ikan adalah...", "options": ["A. Paru-paru", "B. Trakea", "C. Kulit", "D. Insang"], "answer": 3},
    {"q": "Berapa hasil dari 7 x 6?", "options": ["A. 42", "B. 36", "C. 48", "D. 49"], "answer": 0},
    {"q": "Siapakah penemu bola lampu pijar?", "options": ["A. Albert Einstein", "B. Thomas Alva Edison", "C. Isaac Newton", "D. Nikola Tesla"], "answer": 1},
    {"q": "Air yang dipanaskan terus-menerus akan berubah wujud menjadi...", "options": ["A. Es batu", "B. Embun", "C. Uap air (Gas)", "D. Salju"], "answer": 2}
]

# ===============================================================
# LATAR BELAKANG (dirender sekali ke surface supaya ringan)
# ===============================================================
random.seed(7)  # supaya tampilan pohon/bintang konsisten


def build_sky():
    s = pygame.Surface((WIDTH, HEIGHT))
    top, bot = (3, 5, 18), (28, 44, 96)
    for y in range(HEIGHT):
        t = (y / HEIGHT) ** 1.4
        col = tuple(int(top[i] + (bot[i] - top[i]) * t) for i in range(3))
        pygame.draw.line(s, col, (0, y), (WIDTH, y))

    # Pita Bima Sakti (kabut bintang miring)
    band = pygame.Surface((WIDTH, HEIGHT), pygame.SRCALPHA)
    for i in range(70):
        t = i / 69
        cx = 20 + t * (WIDTH - 40) + random.randint(-25, 25)
        cy = 60 + t * 430 + random.randint(-25, 25)
        r = random.randint(35, 85)
        pygame.draw.circle(band, (130, 150, 230, 9), (int(cx), int(cy)), r)
    s.blit(band, (0, 0))

    # Cahaya bulan
    mx, my = WIDTH - 85, 85
    glow = pygame.Surface((260, 260), pygame.SRCALPHA)
    for r in range(120, 30, -6):
        pygame.draw.circle(glow, (235, 235, 200, 5), (130, 130), r)
    s.blit(glow, (mx - 130, my - 130))

    # Bulan
    pygame.draw.circle(s, (248, 246, 220), (mx, my), 30)
    for cx, cy, cr in [(-9, -6, 6), (8, 7, 8), (-4, 13, 4), (11, -10, 4)]:
        pygame.draw.circle(s, (228, 226, 196), (mx + cx, my + cy), cr)
    return s


def draw_tree(surf, x, base_y, trunk_w, top_y, canopy_r, trunk_col, leaf_cols, rim_col, seed):
    rnd = random.Random(seed)
    # Batang meruncing ke atas
    trunk_top = top_y + canopy_r * 0.5
    pygame.draw.polygon(surf, trunk_col, [
        (x - trunk_w, base_y), (x - trunk_w * 0.5, trunk_top),
        (x + trunk_w * 0.5, trunk_top), (x + trunk_w, base_y)])
    # Cabang
    for k in range(5):
        by = trunk_top + k * (base_y - trunk_top) * 0.12
        side = -1 if k % 2 == 0 else 1
        ex = x + side * rnd.randint(45, 95)
        ey = by - rnd.randint(40, 80)
        pygame.draw.line(surf, trunk_col, (x, by + 20), (ex, ey), max(4, int(trunk_w * 0.35)))
    # Mahkota daun berlapis
    for _ in range(34):
        ang = rnd.uniform(0, math.tau)
        dist = rnd.uniform(0, canopy_r)
        bx = x + math.cos(ang) * dist * 1.15
        by = top_y + canopy_r * 0.3 + math.sin(ang) * dist * 0.85
        br = rnd.randint(int(canopy_r * 0.3), int(canopy_r * 0.55))
        pygame.draw.circle(surf, rnd.choice(leaf_cols), (int(bx), int(by)), br)
    # Cahaya bulan tipis di tepi atas-kanan daun
    for _ in range(10):
        ang = rnd.uniform(-math.pi * 0.9, -math.pi * 0.1)
        dist = rnd.uniform(canopy_r * 0.5, canopy_r)
        bx = x + math.cos(ang) * dist * 1.15 + 6
        by = top_y + canopy_r * 0.3 + math.sin(ang) * dist * 0.85
        pygame.draw.circle(surf, rim_col, (int(bx), int(by)), rnd.randint(5, 10))


def build_trees():
    s = pygame.Surface((WIDTH, HEIGHT), pygame.SRCALPHA)
    base = GROUND_Y + 20

    # Pohon latar jauh (kebiruan, lebih pudar)
    far_leaf = [(14, 30, 50), (17, 36, 58), (12, 26, 44)]
    for i, (x, top, r) in enumerate([(160, 270, 105), (385, 250, 105), (530, 230, 95), (5, 300, 100)]):
        draw_tree(s, x, base, 16, top, r, (14, 22, 36), far_leaf, (30, 56, 84), 100 + i)

    # Kabut tipis di antara pohon
    fog = pygame.Surface((WIDTH, HEIGHT), pygame.SRCALPHA)
    for y, a in [(GROUND_Y - 80, 14), (GROUND_Y - 40, 18), (GROUND_Y, 22)]:
        pygame.draw.ellipse(fog, (110, 140, 170, a), (-60, y - 60, WIDTH + 120, 140))
    s.blit(fog, (0, 0))

    # Pohon latar dekat (tinggi, mengisi layar)
    near_leaf = [(9, 26, 18), (12, 33, 22), (15, 39, 27)]
    for i, (x, top, r) in enumerate([(65, 150, 125), (275, 105, 140), (490, 370, 105)]):
        draw_tree(s, x, base, 26, top, r, (24, 16, 12), near_leaf, (40, 78, 66), 200 + i)

    # Tanah
    for y in range(GROUND_Y, HEIGHT):
        t = (y - GROUND_Y) / 140
        col = (int(12 - 4 * t), int(38 - 14 * t), int(20 - 8 * t))
        pygame.draw.line(s, col, (0, y), (WIDTH, y))
    return s


sky_surface = build_sky()
tree_surface = build_trees()

# Bintang berkelip
stars = []
for _ in range(110):
    stars.append({
        "x": random.randint(0, WIDTH), "y": random.randint(0, HEIGHT - 260),
        "r": random.choice([1, 1, 1, 2]), "ph": random.uniform(0, math.tau),
        "sp": random.uniform(0.8, 2.5)})


def draw_stars(t):
    for st in stars:
        b = int(170 + 85 * math.sin(t * st["sp"] + st["ph"]))
        col = (b, b, min(255, b + 20))
        pygame.draw.circle(screen, col, (st["x"], st["y"]), st["r"])
        if st["r"] == 2 and b > 235:
            pygame.draw.line(screen, col, (st["x"] - 4, st["y"]), (st["x"] + 4, st["y"]), 1)
            pygame.draw.line(screen, col, (st["x"], st["y"] - 4), (st["x"], st["y"] + 4), 1)


# ===============================================================
# RUMPUT & BUNGA
# ===============================================================
def make_blades(step, hmin, hmax, cols, wmin, wmax):
    out = []
    for x in range(-4, WIDTH + 4, step):
        h = random.randint(hmin, hmax)
        out.append({"x": x + random.randint(-2, 2), "base_h": h, "h": float(h),
                    "w": random.randint(wmin, wmax), "c": random.choice(cols),
                    "ph": random.uniform(0, math.tau)})
    return out


back_blades = make_blades(6, 70, 150, [(10, 44, 26), (14, 52, 30), (12, 48, 34)], 9, 14)
front_blades = make_blades(7, 40, 100, [(24, 74, 40), (30, 88, 46), (20, 66, 38)], 8, 12)

flowers = []
for i in range(30):
    flowers.append({
        "x": 14 + i * (WIDTH - 28) / 29 + random.randint(-10, 10),
        "base": GROUND_Y + random.randint(5, 55),
        "h": random.randint(110, 235),
        "color": random.choice(FLOWER_COLORS),
        "kind": random.choice(["daisy", "daisy", "tulip"]),
        "n": random.randint(5, 8),
        "r": random.randint(7, 11),
        "rot": random.uniform(0, math.tau),
        "ph": random.uniform(0, math.tau),
        "push": 0.0})
random.shuffle(flowers)

glow_cache = {}


def get_glow(color):
    if color not in glow_cache:
        g = pygame.Surface((64, 64), pygame.SRCALPHA)
        for rad in range(32, 6, -4):
            pygame.draw.circle(g, (*color, 7), (32, 32), rad)
        glow_cache[color] = g
    return glow_cache[color]


def draw_blades(blades, t, mouse_pos, active):
    for g in blades:
        target = g["base_h"]
        push = 0.0
        if active:
            d = math.hypot(g["x"] - mouse_pos[0], GROUND_Y - mouse_pos[1])
            if d < 80:
                k = 1 - d / 80
                target -= 35 * k
                push = (1 if g["x"] >= mouse_pos[0] else -1) * 12 * k
        g["h"] += (target - g["h"]) * 0.2
        sw = math.sin(t * 1.5 + g["ph"] + g["x"] * 0.02) * 5 + push
        x, w, h = g["x"], g["w"], g["h"]
        pygame.draw.polygon(screen, g["c"], [
            (x, GROUND_Y + 4),
            (x + sw * 0.35, GROUND_Y - h * 0.5),
            (x + sw + w / 2, GROUND_Y - h),
            (x + sw * 0.35 + w * 0.6, GROUND_Y - h * 0.5),
            (x + w, GROUND_Y + 4)])


def draw_flower(f, t, mouse_pos, active):
    x, base, h = f["x"], f["base"], f["h"]
    tp = 0.0
    if active:
        d = math.hypot(x - mouse_pos[0], (base - h * 0.5) - mouse_pos[1])
        if d < 90:
            tp = (1 if x >= mouse_pos[0] else -1) * 18 * (1 - d / 90)
    f["push"] += (tp - f["push"]) * 0.15
    sw = math.sin(t * 1.3 + f["ph"]) * 7 + f["push"]

    pts = [(x + sw * (s / 6) ** 2, base - h * s / 6) for s in range(7)]
    pygame.draw.lines(screen, (30, 100, 50), False, pts, 3)
    pygame.draw.lines(screen, (55, 150, 75), False, [(px - 1, py) for px, py in pts], 1)

    # Daun di batang
    for s, side in ((2, -1), (4, 1)):
        px, py = pts[s]
        pygame.draw.polygon(screen, (34, 120, 56), [
            (px, py), (px + side * 10, py - 9), (px + side * 24, py - 8), (px + side * 11, py - 1)])

    hx, hy = pts[-1]
    r, color = f["r"], f["color"]
    glow = get_glow(color)
    screen.blit(glow, (hx - 32, hy - 32))
    light = tuple(min(255, c + 40) for c in color)

    if f["kind"] == "daisy":
        for k in range(f["n"]):
            a = k * math.tau / f["n"] + f["rot"]
            px, py = hx + math.cos(a) * r * 0.95, hy + math.sin(a) * r * 0.95
            pygame.draw.circle(screen, color, (int(px), int(py)), int(r * 0.62))
            pygame.draw.circle(screen, light, (int(px), int(py)), int(r * 0.3))
        pygame.draw.circle(screen, (255, 210, 60), (int(hx), int(hy)), int(r * 0.5))
        pygame.draw.circle(screen, (200, 120, 20), (int(hx), int(hy)), max(1, int(r * 0.2)))
    else:  # tulip
        pygame.draw.ellipse(screen, color, (hx - r * 0.95, hy - r * 1.0, r * 0.95, r * 1.6))
        pygame.draw.ellipse(screen, color, (hx, hy - r * 1.0, r * 0.95, r * 1.6))
        pygame.draw.ellipse(screen, light, (hx - r * 0.45, hy - r * 1.4, r * 0.9, r * 1.8))
        pygame.draw.circle(screen, (40, 120, 60), (int(hx), int(hy + r * 0.7)), max(2, int(r * 0.3)))


def draw_background(mouse_pos, is_playing, t):
    screen.blit(sky_surface, (0, 0))
    draw_stars(t)
    screen.blit(tree_surface, (0, 0))
    draw_blades(back_blades, t, mouse_pos, is_playing)
    for f in flowers:
        draw_flower(f, t, mouse_pos, is_playing)
    draw_blades(front_blades, t, mouse_pos, is_playing)


# ===============================================================
# KUNANG-KUNANG
# ===============================================================
class Firefly:
    def __init__(self):
        self.reset()

    def reset(self):
        self.x = random.randint(40, WIDTH - 40)
        self.y = random.randint(80, HEIGHT - 220)
        self.vx = random.uniform(-1.2, 1.2)
        self.vy = random.uniform(-1.2, 1.2)
        self.pulse = random.uniform(0, math.pi * 2)
        self.wing_flap = 0

    def update(self):
        self.vx += random.uniform(-0.15, 0.15)
        self.vy += random.uniform(-0.15, 0.15)
        speed = math.hypot(self.vx, self.vy)
        if speed > 2.0:
            self.vx = (self.vx / speed) * 2.0
            self.vy = (self.vy / speed) * 2.0
        self.x += self.vx
        self.y += self.vy
        if self.x < 30 or self.x > WIDTH - 30:
            self.vx *= -1
        if self.y < 50 or self.y > HEIGHT - 200:
            self.vy *= -1
        self.pulse += 0.08
        self.wing_flap += 0.4

    def draw(self, surface):
        glow_radius = int(14 + math.sin(self.pulse) * 5)
        alpha = int(100 + math.sin(self.pulse) * 50)
        glow_surf = pygame.Surface((glow_radius * 2, glow_radius * 2), pygame.SRCALPHA)
        pygame.draw.circle(glow_surf, (*FIREFLY_GLOW, alpha), (glow_radius, glow_radius), glow_radius)
        surface.blit(glow_surf, (int(self.x - glow_radius), int(self.y - glow_radius)))

        body_rect = pygame.Rect(int(self.x - 3), int(self.y - 5), 6, 10)
        pygame.draw.ellipse(surface, (80, 50, 20), body_rect)
        pygame.draw.circle(surface, FIREFLY_CORE, (int(self.x), int(self.y + 2)), 3)

        wing_offset = math.sin(self.wing_flap) * 5
        pygame.draw.line(surface, (255, 255, 255), (int(self.x), int(self.y)),
                         (int(self.x - 7 - wing_offset), int(self.y - 4)), 1)
        pygame.draw.line(surface, (255, 255, 255), (int(self.x), int(self.y)),
                         (int(self.x + 7 + wing_offset), int(self.y - 4)), 1)


# ===============================================================
# JARING 3D
# Tangan/gagang tetap di kursor. Lingkaran jaring berputar (yaw) mengikuti
# posisi mouse kiri-kanan, kantongnya ikut berubah sudut pandang.
# ===============================================================
NET_R = 38          # jari-jari lingkaran jaring
NET_OFF = 92        # jarak pusat lingkaran dari tangan (ke atas)
BAG_DEPTH = 62      # kedalaman kantong
BAG_SAG = 52        # kantong menggantung ke bawah
MAX_YAW = math.radians(68)
net_yaw = 0.0


def update_net_yaw(mouse_pos):
    global net_yaw
    target = max(-1.0, min(1.0, (mouse_pos[0] - WIDTH / 2) / (WIDTH / 2))) * MAX_YAW
    net_yaw += (target - net_yaw) * 0.18


def net_catch_ellipse(mouse_pos):
    cx, cy = mouse_pos[0], mouse_pos[1] - NET_OFF
    rx = max(NET_R * abs(math.cos(net_yaw)), 12) + 8
    ry = NET_R + 8
    return cx, cy, rx, ry


def draw_net(cursor_pos, caught_n, t):
    mx, my = cursor_pos
    cx, cy = mx, my - NET_OFF
    yaw = net_yaw
    cos_y, sin_y = math.cos(yaw), math.sin(yaw)

    def project(X, Y, Z):
        f = 1 + Z * 0.0035
        return (cx + (X - cx) * f, cy + (Y - cy) * f)

    def ring_point(s, scale, ang):
        # Titik pada cincin ke-s sepanjang sumbu kantong (menjauh dari penonton)
        px = cx + sin_y * BAG_DEPTH * s
        py = cy + BAG_SAG * (s ** 1.4)
        pz = -cos_y * BAG_DEPTH * s
        u = NET_R * scale * math.cos(ang)
        v = NET_R * scale * math.sin(ang)
        return project(px + u * cos_y, py + v, pz + u * sin_y)

    # --- Kantong jaring (surface kecil transparan) ---
    ox, oy = int(cx - 150), int(cy - 110)
    net_surf = pygame.Surface((300, 300), pygame.SRCALPHA)
    N = 16
    rings = [(0.0, 1.0), (0.33, 0.86), (0.66, 0.58), (1.0, 0.0)]
    grid = []
    for s, sc in rings:
        row = []
        for i in range(N):
            ang = i * math.tau / N
            px, py = ring_point(s, sc, ang)
            row.append((px - ox, py - oy))
        grid.append(row)

    for r in range(len(rings) - 1):
        for i in range(N):
            j = (i + 1) % N
            quad = [grid[r][i], grid[r][j], grid[r + 1][j], grid[r + 1][i]]
            pygame.draw.polygon(net_surf, (255, 255, 255, 22), quad)

    mesh = (225, 230, 240, 150)
    for i in range(N):                      # garis memanjang
        for r in range(len(rings) - 1):
            pygame.draw.line(net_surf, mesh, grid[r][i], grid[r + 1][i], 1)
    for r in range(1, len(rings) - 1):      # cincin melintang
        pygame.draw.lines(net_surf, mesh, True, grid[r], 1)

    # Kunang-kunang yang sudah tertangkap berkelip di dalam kantong
    for i in range(min(caught_n, 6)):
        px, py = ring_point(0.55, 0.3, i * 1.1 + t * 1.5)
        px, py = px - ox, py - oy
        pygame.draw.circle(net_surf, (*FIREFLY_GLOW, 90), (int(px), int(py)), 8)
        pygame.draw.circle(net_surf, FIREFLY_CORE, (int(px), int(py)), 3)

    screen.blit(net_surf, (ox, oy))

    # --- Gagang (tetap di tangan, tidak ikut berputar) ---
    bottom = (cx, cy + NET_R)
    pygame.draw.line(screen, HANDLE_COLOR, (mx, my), bottom, 8)
    pygame.draw.line(screen, (170, 115, 55), (mx - 2, my), (bottom[0] - 2, bottom[1]), 2)
    pygame.draw.line(screen, (70, 42, 15), (mx, my), (mx, my - 30), 10)  # genggaman

    # --- Lingkaran bingkai (elips 3D, sisi dekat lebih terang & tebal) ---
    M = 36
    pts, zs = [], []
    for i in range(M + 1):
        a = i * math.tau / M
        u, v = NET_R * math.cos(a), NET_R * math.sin(a)
        Z = u * sin_y
        pts.append(project(cx + u * cos_y, cy + v, Z))
        zs.append(Z)
    for i in range(M):
        shade = 0.5 + 0.5 * (zs[i] / NET_R)
        col = (int(150 + 90 * shade), int(160 + 85 * shade), int(175 + 75 * shade))
        w = max(3, int(4 + 2 * shade))
        pygame.draw.line(screen, col, pts[i], pts[i + 1], w)
        pygame.draw.circle(screen, col, (int(pts[i][0]), int(pts[i][1])), w // 2)

    # --- Tangan pemegang gagang ---
    pygame.draw.circle(screen, (240, 200, 160), (mx, my), 8)
    pygame.draw.circle(screen, (190, 150, 110), (mx, my), 8, 2)


# ===============================================================
# JUDUL
# ===============================================================
def draw_glow_text(text, font, center, color=GOLD):
    shadow = font.render(text, True, (70, 40, 0))
    screen.blit(shadow, shadow.get_rect(center=(center[0] + 3, center[1] + 3)))
    surf = font.render(text, True, color)
    screen.blit(surf, surf.get_rect(center=center))


# ===============================================================
# STATUS GAME
# ===============================================================
state = "HOME"  # HOME, PLAYING, PAUSED, QUIZ, GAMEOVER
fireflies = [Firefly() for _ in range(10)]
score = 0
caught_count = 0

logo_y = -100.0
logo_target_y = 220.0
logo_vel_y = 0.0
gravity = 0.7
bounce = -0.5

available_questions = QUESTIONS.copy()
random.shuffle(available_questions)
current_question = None
feedback_text = ""
feedback_timer = 0

play_btn_rect = pygame.Rect(WIDTH // 2 - 45, 420, 90, 90)
pause_btn_rect = pygame.Rect(WIDTH - 60, 20, 40, 40)
resume_btn_rect = pygame.Rect(WIDTH // 2 - 110, 380, 220, 55)
exit_btn_rect = pygame.Rect(WIDTH // 2 - 110, 455, 220, 55)

# Loop Utama
running = True
while running:
    t = pygame.time.get_ticks() / 1000.0
    mouse_pos = pygame.mouse.get_pos()

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

        if state == "HOME":
            if event.type == pygame.MOUSEBUTTONDOWN and event.button == 1:
                if play_btn_rect.collidepoint(mouse_pos):
                    state = "PLAYING"
                    pygame.mouse.set_visible(False)

        elif state == "PLAYING":
            if event.type == pygame.MOUSEBUTTONDOWN and event.button == 1:
                if pause_btn_rect.collidepoint(mouse_pos):
                    state = "PAUSED"
                    pygame.mouse.set_visible(True)
                else:
                    # Tangkap: cek apakah kunang-kunang berada di dalam elips jaring
                    ncx, ncy, rx, ry = net_catch_ellipse(mouse_pos)
                    for ff in fireflies[:]:
                        if ((ff.x - ncx) / rx) ** 2 + ((ff.y - ncy) / ry) ** 2 <= 1:
                            fireflies.remove(ff)
                            caught_count += 1
                            if available_questions:
                                current_question = available_questions.pop()
                                state = "QUIZ"
                                pygame.mouse.set_visible(True)
                            break

        elif state == "PAUSED":
            if event.type == pygame.MOUSEBUTTONDOWN and event.button == 1:
                if resume_btn_rect.collidepoint(mouse_pos):
                    state = "PLAYING"
                    pygame.mouse.set_visible(False)
                elif exit_btn_rect.collidepoint(mouse_pos):
                    state = "HOME"
                    pygame.mouse.set_visible(True)
                    fireflies = [Firefly() for _ in range(10)]
                    available_questions = QUESTIONS.copy()
                    random.shuffle(available_questions)
                    score = 0
                    caught_count = 0

        elif state == "QUIZ" and feedback_timer == 0:
            if event.type == pygame.MOUSEBUTTONDOWN and event.button == 1:
                for i in range(4):
                    opt_rect = pygame.Rect(WIDTH // 2 - 220, 350 + i * 65, 440, 50)
                    if opt_rect.collidepoint(mouse_pos):
                        if i == current_question["answer"]:
                            score += 10
                            feedback_text = "BENAR! +10 Poin"
                        else:
                            correct_ans = current_question["options"][current_question["answer"]]
                            feedback_text = f"SALAH! Jawabannya: {correct_ans}"
                        feedback_timer = 90

        elif state == "GAMEOVER":
            if event.type == pygame.MOUSEBUTTONDOWN and event.button == 1:
                restart_rect = pygame.Rect(WIDTH // 2 - 110, 520, 220, 55)
                if restart_rect.collidepoint(mouse_pos):
                    fireflies = [Firefly() for _ in range(10)]
                    available_questions = QUESTIONS.copy()
                    random.shuffle(available_questions)
                    score = 0
                    caught_count = 0
                    state = "PLAYING"
                    pygame.mouse.set_visible(False)

    # --- UPDATE LOGIKA ---
    if state in ("PLAYING", "HOME"):
        for ff in fireflies:
            ff.update()

    if state == "PLAYING":
        update_net_yaw(mouse_pos)

    if state == "HOME":
        logo_vel_y += gravity
        logo_y += logo_vel_y
        if logo_y >= logo_target_y:
            logo_y = logo_target_y
            logo_vel_y *= bounce
            if abs(logo_vel_y) < 1.2:
                logo_vel_y = 0

    elif state == "QUIZ" and feedback_timer > 0:
        feedback_timer -= 1
        if feedback_timer == 0:
            feedback_text = ""
            if len(fireflies) == 0:
                state = "GAMEOVER"
            else:
                state = "PLAYING"
                pygame.mouse.set_visible(False)

    # --- RENDER GRAFIK ---
    draw_background(mouse_pos, state == "PLAYING", t)

    for ff in fireflies:
        ff.draw(screen)

    if state == "HOME":
        draw_glow_text("Catch the Fireflies", font_logo, (WIDTH // 2, int(logo_y)))
        draw_glow_text("and Answer!", font_logo, (WIDTH // 2, int(logo_y) + 58))

        play_col = BUTTON_HOVER if play_btn_rect.collidepoint(mouse_pos) else BUTTON_COLOR
        pygame.draw.circle(screen, play_col, play_btn_rect.center, 45)
        pygame.draw.circle(screen, WHITE, play_btn_rect.center, 45, 3)
        pygame.draw.polygon(screen, WHITE, [
            (play_btn_rect.centerx - 12, play_btn_rect.centery - 18),
            (play_btn_rect.centerx - 12, play_btn_rect.centery + 18),
            (play_btn_rect.centerx + 18, play_btn_rect.centery)])

    elif state == "PLAYING":
        hud_text = font_hud.render(f"Tertangkap: {caught_count}/10  |  Skor: {score}", True, WHITE)
        screen.blit(hud_text, (20, 20))

        pause_col = (70, 90, 130) if pause_btn_rect.collidepoint(mouse_pos) else (40, 60, 90)
        pygame.draw.rect(screen, pause_col, pause_btn_rect, border_radius=8)
        pygame.draw.rect(screen, WHITE, pause_btn_rect, 2, border_radius=8)
        pygame.draw.rect(screen, WHITE, (pause_btn_rect.x + 12, pause_btn_rect.y + 11, 5, 18))
        pygame.draw.rect(screen, WHITE, (pause_btn_rect.x + 23, pause_btn_rect.y + 11, 5, 18))

        draw_net(mouse_pos, caught_count, t)

    elif state == "PAUSED":
        panel = pygame.Rect(WIDTH // 2 - 160, 280, 320, 300)
        pygame.draw.rect(screen, PANEL_BG, panel, border_radius=20)
        pygame.draw.rect(screen, GOLD, panel, 3, border_radius=20)

        p_title = font_title.render("Game Dijeda", True, GOLD)
        screen.blit(p_title, p_title.get_rect(center=(WIDTH // 2, 335)))

        r_col = BUTTON_HOVER if resume_btn_rect.collidepoint(mouse_pos) else BUTTON_COLOR
        pygame.draw.rect(screen, r_col, resume_btn_rect, border_radius=12)
        pygame.draw.rect(screen, WHITE, resume_btn_rect, 2, border_radius=12)
        r_text = font_btn.render("Lanjutkan", True, WHITE)
        screen.blit(r_text, r_text.get_rect(center=resume_btn_rect.center))

        e_col = (200, 70, 70) if exit_btn_rect.collidepoint(mouse_pos) else (150, 40, 40)
        pygame.draw.rect(screen, e_col, exit_btn_rect, border_radius=12)
        pygame.draw.rect(screen, WHITE, exit_btn_rect, 2, border_radius=12)
        e_text = font_btn.render("Selesai", True, WHITE)
        screen.blit(e_text, e_text.get_rect(center=exit_btn_rect.center))

    elif state == "QUIZ":
        panel = pygame.Rect(WIDTH // 2 - 240, 180, 480, 600)
        pygame.draw.rect(screen, (20, 30, 55), panel, border_radius=20)
        pygame.draw.rect(screen, GOLD, panel, 3, border_radius=20)

        header = font_hud.render(f"Kunang-Kunang #{caught_count} Tertangkap!", True, GOLD)
        screen.blit(header, header.get_rect(center=(WIDTH // 2, 220)))

        words = current_question["q"].split(' ')
        lines = []
        curr_line = ""
        for w in words:
            if font_question.size(curr_line + w)[0] < 420:
                curr_line += w + " "
            else:
                lines.append(curr_line)
                curr_line = w + " "
        lines.append(curr_line)

        for idx, line in enumerate(lines):
            q_surf = font_question.render(line, True, WHITE)
            screen.blit(q_surf, q_surf.get_rect(center=(WIDTH // 2, 270 + idx * 25)))

        for i, opt in enumerate(current_question["options"]):
            opt_rect = pygame.Rect(WIDTH // 2 - 220, 350 + i * 65, 440, 50)
            is_hover = opt_rect.collidepoint(mouse_pos) and feedback_timer == 0
            box_color = (50, 80, 130) if is_hover else (35, 50, 85)
            pygame.draw.rect(screen, box_color, opt_rect, border_radius=10)
            pygame.draw.rect(screen, (120, 160, 220), opt_rect, 2, border_radius=10)
            opt_surf = font_option.render(opt, True, WHITE)
            screen.blit(opt_surf, (opt_rect.x + 15, opt_rect.y + 15))

        if feedback_text:
            fb_color = (100, 255, 120) if "BENAR" in feedback_text else (255, 100, 100)
            fb_surf = font_hud.render(feedback_text, True, fb_color)
            screen.blit(fb_surf, fb_surf.get_rect(center=(WIDTH // 2, 630)))

    elif state == "GAMEOVER":
        panel = pygame.Rect(WIDTH // 2 - 210, 260, 420, 360)
        pygame.draw.rect(screen, (20, 30, 55), panel, border_radius=20)
        pygame.draw.rect(screen, GOLD, panel, 3, border_radius=20)

        over_title = font_title.render("Permainan Selesai!", True, GOLD)
        screen.blit(over_title, over_title.get_rect(center=(WIDTH // 2, 330)))

        final_score = font_btn.render(f"Skor Akhir: {score} / 100", True, WHITE)
        screen.blit(final_score, final_score.get_rect(center=(WIDTH // 2, 420)))

        restart_rect = pygame.Rect(WIDTH // 2 - 110, 520, 220, 55)
        r_col = BUTTON_HOVER if restart_rect.collidepoint(mouse_pos) else BUTTON_COLOR
        pygame.draw.rect(screen, r_col, restart_rect, border_radius=15)
        pygame.draw.rect(screen, WHITE, restart_rect, 2, border_radius=15)
        r_text = font_btn.render("MAIN LAGI", True, WHITE)
        screen.blit(r_text, r_text.get_rect(center=restart_rect.center))

    pygame.display.flip()
    clock.tick(60)

pygame.quit()
sys.exit()
