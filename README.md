#!/usr/bin/env python3
"""Pixel-art asset generator for the GitHub profile README.

Usage:
    python3 make_assets.py "YOUR NAME" "FULL STACK DEVELOPER"

Edit SKILLS below (name, level out of 10), run the script, and commit the
refreshed files in ./assets. Every shape is drawn from square cells with
crisp edges, so nothing blurs at any zoom level.
"""
import html
import math
import os
import random
import sys

NAME = sys.argv[1] if len(sys.argv) > 1 else "YOUR NAME"
TAGLINE = sys.argv[2] if len(sys.argv) > 2 else "FULL STACK DEVELOPER"
SKILLS = [("JAVASCRIPT", 8), ("PYTHON", 7), ("REACT", 8), ("NODE", 6), ("SQL", 5)]

OUT = os.path.join(os.path.dirname(os.path.abspath(__file__)), "assets")
os.makedirs(OUT, exist_ok=True)

# Palette
NIGHT = "#0d0420"
GRAPE = "#1a0b2e"
VIOLET = "#7b2fff"
DEEP = "#5e26b0"
ORCHID = "#c77dff"
LAVENDER = "#f3e5ff"
MAGENTA = "#ff4fd8"   # the one hot accent

# 5x7 bitmap font
_F = {
    "A": ".###./#...#/#...#/#####/#...#/#...#/#...#",
    "B": "####./#...#/#...#/####./#...#/#...#/####.",
    "C": ".####/#..../#..../#..../#..../#..../.####",
    "D": "####./#...#/#...#/#...#/#...#/#...#/####.",
    "E": "#####/#..../#..../####./#..../#..../#####",
    "F": "#####/#..../#..../####./#..../#..../#....",
    "G": ".####/#..../#..../#..##/#...#/#...#/.###.",
    "H": "#...#/#...#/#...#/#####/#...#/#...#/#...#",
    "I": "#####/..#../..#../..#../..#../..#../#####",
    "J": "..###/...#./...#./...#./...#./#..#./.##..",
    "K": "#...#/#..#./#.#../##.../#.#../#..#./#...#",
    "L": "#..../#..../#..../#..../#..../#..../#####",
    "M": "#...#/##.##/#.#.#/#.#.#/#...#/#...#/#...#",
    "N": "#...#/##..#/#.#.#/#..##/#...#/#...#/#...#",
    "O": ".###./#...#/#...#/#...#/#...#/#...#/.###.",
    "P": "####./#...#/#...#/####./#..../#..../#....",
    "Q": ".###./#...#/#...#/#...#/#.#.#/#..#./.##.#",
    "R": "####./#...#/#...#/####./#.#../#..#./#...#",
    "S": ".####/#..../#..../.###./....#/....#/####.",
    "T": "#####/..#../..#../..#../..#../..#../..#..",
    "U": "#...#/#...#/#...#/#...#/#...#/#...#/.###.",
    "V": "#...#/#...#/#...#/#...#/#...#/.#.#./..#..",
    "W": "#...#/#...#/#...#/#.#.#/#.#.#/##.##/#...#",
    "X": "#...#/#...#/.#.#./..#../.#.#./#...#/#...#",
    "Y": "#...#/#...#/.#.#./..#../..#../..#../..#..",
    "Z": "#####/....#/...#./..#../.#.../#..../#####",
    "0": ".###./#...#/#..##/#.#.#/##..#/#...#/.###.",
    "1": "..#../.##../..#../..#../..#../..#../.###.",
    "2": ".###./#...#/....#/...#./..#../.#.../#####",
    "3": "####./....#/....#/.###./....#/....#/####.",
    "4": "#...#/#...#/#...#/#####/....#/....#/....#",
    "5": "#####/#..../####./....#/....#/#...#/.###.",
    "6": ".###./#..../#..../####./#...#/#...#/.###.",
    "7": "#####/....#/...#./..#../.#.../.#.../.#...",
    "8": ".###./#...#/#...#/.###./#...#/#...#/.###.",
    "9": ".###./#...#/#...#/.####/....#/....#/.###.",
    "-": "...../...../...../#####/...../...../.....",
    ".": "...../...../...../...../...../...../..#..",
    "!": "..#../..#../..#../..#../..#../...../..#..",
    "/": "....#/...#./...#./..#../.#.../.#.../#....",
    ":": "...../..#../...../...../...../..#../.....",
    "&": ".##../#..#./#.#../.#..#/#..##/#..#./.##.#",
    "'": "..#../..#../...../...../...../...../.....",
    "+": "...../..#../..#../#####/..#../..#../.....",
    " ": ".../.../.../.../.../.../...",
}
FONT = {k: v.split("/") for k, v in _F.items()}

ICONS = {
    "heart": "..#.#../.#####./#######/#######/.#####./..###../...#...".replace("..#.#..", ".##.##."),
    "star": "...#.../..###../#######/.#####./..###../.##.##./##...##",
    "bolt": "....##./...##../..##.../.#####./...##../..##.../.##....",
    "gem": "..###../.#####./#######/.#####./..###../...#.../.......",
    "flag": "#####../#####../#.###../#....../#....../#....../#......",
}
ICONS = {k: v.split("/") for k, v in ICONS.items()}


def rect(x, y, w, h, fill=None):
    f = f' fill="{fill}"' if fill else ""
    return f'<rect x="{x}" y="{y}" width="{w}" height="{h}"{f}/>'


def svg(w, h, body, title, style=""):
    t = html.escape(title, quote=True)
    return (
        f'<svg xmlns="http://www.w3.org/2000/svg" width="{w}" height="{h}" '
        f'viewBox="0 0 {w} {h}" shape-rendering="crispEdges" role="img" aria-label="{t}">'
        f"{style}{body}</svg>\n"
    )


def adv(ch):
    return 4 if ch == " " else 6


def text_width(s, sc):
    return (sum(adv(c) for c in s.upper()) - 1) * sc


def bitmap(rows, x, y, sc):
    out = []
    for r, row in enumerate(rows):
        c = 0
        while c < len(row):
            if row[c] == "#":
                s = c
                while c < len(row) and row[c] == "#":
                    c += 1
                out.append(rect(x + s * sc, y + r * sc, (c - s) * sc, sc))
            else:
                c += 1
    return "".join(out)


def pixel_text(s, x, y, sc, fill, shadow=None, shadow_off=None):
    def run(ox, oy, color):
        cx, parts = x + ox, []
        for ch in s.upper():
            parts.append(bitmap(FONT.get(ch, FONT[" "]), cx, y + oy, sc))
            cx += adv(ch) * sc
        return f'<g fill="{color}">{"".join(parts)}</g>'

    out = ""
    if shadow:
        off = shadow_off if shadow_off is not None else sc
        out += run(off, off, shadow)
    return out + run(0, 0, fill)


def mix(a, b, t):
    pa = [int(a[i:i + 2], 16) for i in (1, 3, 5)]
    pb = [int(b[i:i + 2], 16) for i in (1, 3, 5)]
    return "#" + "".join(f"{round(pa[i] + (pb[i] - pa[i]) * t):02x}" for i in range(3))


def panel(w, h, border=VIOLET, fill=GRAPE):
    """Rectangle with notched pixel corners."""
    return (
        rect(4, 0, w - 8, h, border) + rect(0, 4, w, h - 8, border)
        + rect(8, 4, w - 16, h - 8, fill) + rect(4, 8, w - 8, h - 16, fill)
    )


def write(name, content):
    with open(os.path.join(OUT, name), "w", encoding="utf-8") as f:
        f.write(content)
    print("wrote", name)


# ---------------------------------------------------------------- banner
def banner():
    W, H, U, HZ = 960, 320, 8, 192
    b = []
    sky = ["#0d0420", "#140730", "#1f0b45", "#2d1066", "#431a8c", "#5e26b0", "#8a3fd1", "#b565e8"]
    bh = HZ // len(sky)
    for i, c in enumerate(sky):
        b.append(rect(0, i * bh, W, bh, c))
    for i in range(1, len(sky)):          # dithered band edges
        y = i * bh - U
        for cx in range(0, W, U):
            if (cx // U) % 2 == 0:
                b.append(rect(cx, y, U, U, sky[i]))

    # title geometry (also used to keep stars clear of the text)
    sc = next(s for s in (9, 8, 7, 6, 5, 4, 3) if text_width(NAME, s) <= 880)
    tw = text_width(NAME, sc)
    tx, ty = (W - tw) // 2, 20
    sub_sc = 4
    sub_w = text_width(TAGLINE, sub_sc)
    sub_y = ty + 7 * sc + 14

    rnd = random.Random(7)
    stars = []
    while len(stars) < 44:
        x, y = rnd.randrange(1, W // U - 1) * U, rnd.randrange(0, 15) * U
        if tx - 24 < x < tx + tw + 24 and y < sub_y + 40:
            continue
        if (W - sub_w) // 2 - 24 < x < (W + sub_w) // 2 + 24 and y < sub_y + 40:
            continue
        stars.append((x, y))
    for n, (x, y) in enumerate(stars):
        size = 8 if n % 7 == 0 else 4
        off = (U - size) // 2
        cls = ' class="b" style="animation-delay:%.1fs"' % ((n % 6) * 0.4) if n % 3 == 0 else ""
        b.append(f'<rect x="{x + off}" y="{y + off}" width="{size}" height="{size}" fill="{LAVENDER}"{cls}/>')

    # striped pixel sun
    cx, R = 480, 64
    rows = R // U
    for j in range(rows):
        if j in (5, 7):
            continue
        y = HZ - R + j * U
        dy = abs(y + U / 2 - HZ)
        n = int(math.sqrt(R * R - dy * dy) // U)
        if n:
            b.append(rect(cx - n * U, y, 2 * n * U, U, mix("#f0c2ff", MAGENTA, j / (rows - 1))))

    # stepped mountains
    peaks = [(14, 7), (30, 4), (46, 3), (74, 4), (92, 6), (108, 9)]
    for i in range(W // U):
        h = max(max(0, p - abs(i - c)) for c, p in peaks)
        if h:
            b.append(rect(i * U, HZ - h * U, U, h * U, "#190a30"))
            b.append(rect(i * U, HZ - h * U, U, 4, VIOLET))

    # grid floor
    b.append(rect(0, HZ, W, H - HZ, "#0f0522"))
    for y in (204, 220, 244, 276, 316):
        b.append(rect(0, y, W, 4, VIOLET))
    for X0 in range(-960, 1921, 160):
        for y in range(HZ, H, 4):
            ta, tb = (y - HZ) / (H - HZ), (y + 4 - HZ) / (H - HZ)
            xa = int((480 + (X0 - 480) * ta) // 4 * 4)
            xb = int((480 + (X0 - 480) * tb) // 4 * 4)
            lo, hi = max(0, min(xa, xb)), min(W, max(xa, xb) + 4)
            if 0 < hi - lo <= 28:
                b.append(rect(lo, y, hi - lo, 4, "#9d4edd"))
    b.append(rect(0, HZ - 4, W, 8, MAGENTA))      # horizon glow

    # text
    b.append(pixel_text(NAME, tx, ty, sc, LAVENDER, "#b02fd6"))
    b.append(pixel_text(TAGLINE, (W - sub_w) // 2, sub_y, sub_sc, "#e9b8ff", NIGHT))

    # frame
    for r in (rect(0, 0, W, 4), rect(0, H - 4, W, 4), rect(0, 0, 4, H), rect(W - 4, 0, 4, H)):
        b.append(r.replace("/>", f' fill="{VIOLET}"/>'))

    style = (
        "<style>.b{animation:bl 2.4s steps(1) infinite}"
        "@keyframes bl{0%{opacity:1}50%{opacity:.15}}"
        "@media (prefers-reduced-motion:reduce){.b{animation:none}}</style>"
    )
    write("banner.svg", svg(W, H, "".join(b), f"{NAME}, {TAGLINE}: pixel art purple sunset", style))


# --------------------------------------------------------------- headers
def header(fname, label, icon):
    sc = 4
    tw = text_width(label, sc)
    W, H = max(280, 64 + tw + 36), 64
    body = panel(W, H)
    body += f'<g fill="{DEEP}">{bitmap(ICONS[icon], 22, 20, 4)}</g>'
    body += f'<g fill="{MAGENTA}">{bitmap(ICONS[icon], 20, 18, 4)}</g>'
    body += pixel_text(label, 64, 18, sc, LAVENDER, DEEP)
    write(fname, svg(W, H, body, label))


def divider():
    W, cols = 960, 120
    cyc = ["#3d1670", DEEP, VIOLET, ORCHID, VIOLET, DEEP]
    b = []
    for i in range(cols):
        c = MAGENTA if 57 <= i <= 62 else cyc[i % len(cyc)]
        b.append(rect(i * 8, 0, 8, 8, c))
    write("divider.svg", svg(W, 8, "".join(b), "divider"))


# ----------------------------------------------------------------- skills
def skills():
    sc, pad, row_h = 3, 28, 40
    lw = max(text_width(n, sc) for n, _ in SKILLS)
    bars_x = pad + lw + 28
    bars_w = 10 * 20 - 4
    val_x = bars_x + bars_w + 24
    W = val_x + text_width("10/10", sc) + pad
    H = pad * 2 + (len(SKILLS) - 1) * row_h + 21
    b = [panel(W, H)]
    for i, (name, lvl) in enumerate(SKILLS):
        y = pad + i * row_h
        b.append(pixel_text(name, pad, y, sc, LAVENDER))
        for k in range(10):
            x = bars_x + k * 20
            if k < lvl:
                b.append(rect(x, y + 2, 16, 16, "#9d4edd"))
                b.append(rect(x, y + 2, 16, 4, ORCHID))
                b.append(rect(x, y + 14, 16, 4, DEEP))
            else:
                b.append(rect(x, y + 2, 16, 16, "#2a1052"))
        b.append(pixel_text(f"{lvl}/10", val_x, y, sc, MAGENTA))
    summary = "Skill levels: " + ", ".join(f"{n.title()} {l}/10" for n, l in SKILLS)
    write("skills.svg", svg(W, H, "".join(b), summary))


banner()
header("h-about.svg", "ABOUT ME", "heart")
header("h-skills.svg", "SKILLS", "bolt")
header("h-stats.svg", "GITHUB STATS", "star")
header("h-projects.svg", "PROJECTS", "gem")
header("h-contact.svg", "CONTACT", "flag")
divider()
skills()
