import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation
from matplotlib.patches import Circle, Rectangle, Polygon
import cv2
import os

# Create output directory
if not os.path.exists('anime_frames'):
    os.makedirs('anime_frames')

# Create figure and axis
fig, ax = plt.subplots(figsize=(10, 8), dpi=100)
ax.set_xlim(0, 10)
ax.set_ylim(0, 10)
ax.set_aspect('equal')
ax.axis('off')

# Color palette (anime style)
SKY_BLUE = '#87CEEB'
GRASS_GREEN = '#228B22'
SUNSET_ORANGE = '#FF6347'
CHARACTER_SKIN = '#FFDBAC'
CHARACTER_HAIR = '#FF1493'

def draw_background(ax, frame):
    """Draw anime-style background"""
    # Sky gradient effect
    sky_color = plt.cm.Blues(0.3 + 0.3 * np.sin(frame / 20))
    ax.add_patch(Rectangle((0, 5), 10, 5, facecolor=SKY_BLUE, edgecolor='none'))
    
    # Grass
    ax.add_patch(Rectangle((0, 0), 10, 5, facecolor=GRASS_GREEN, edgecolor='none'))
    
    # Clouds (moving)
    cloud_x = 2 + 4 * np.sin(frame / 30)
    ax.add_patch(Circle((cloud_x, 8), 0.5, facecolor='white', alpha=0.8))
    ax.add_patch(Circle((cloud_x + 0.5, 8.2), 0.4, facecolor='white', alpha=0.8))
    ax.add_patch(Circle((cloud_x - 0.5, 8.2), 0.4, facecolor='white', alpha=0.8))

def draw_character(ax, frame):
    """Draw anime character"""
    # Character position (walking animation)
    char_x = 2 + 3 * np.sin(frame / 40)
    char_y = 3.5
    
    # Head
    head = Circle((char_x, char_y + 1.5), 0.4, facecolor=CHARACTER_SKIN, edgecolor='black', linewidth=2)
    ax.add_patch(head)
    
    # Hair
    hair = Polygon([
        (char_x - 0.4, char_y + 1.9),
        (char_x + 0.4, char_y + 1.9),
        (char_x + 0.3, char_y + 1.3),
        (char_x - 0.3, char_y + 1.3)
    ], facecolor=CHARACTER_HAIR, edgecolor='black', linewidth=2)
    ax.add_patch(hair)
    
    # Eyes
    eye_offset = 0.1 * np.sin(frame / 15)
    ax.plot(char_x - 0.15, char_y + 1.5 + eye_offset, 'ko', markersize=5)
    ax.plot(char_x + 0.15, char_y + 1.5 + eye_offset, 'ko', markersize=5)
    
    # Body
    body = Rectangle((char_x - 0.25, char_y + 0.5), 0.5, 0.9, facecolor='#FF69B4', edgecolor='black', linewidth=2)
    ax.add_patch(body)
    
    # Arms (swinging animation)
    arm_swing = 0.3 * np.sin(frame / 20)
    ax.plot([char_x - 0.25, char_x - 0.25 - arm_swing], [char_y + 0.9, char_y + 0.5], 'k-', linewidth=3)
    ax.plot([char_x + 0.25, char_x + 0.25 + arm_swing], [char_y + 0.9, char_y + 0.5], 'k-', linewidth=3)
    
    # Legs (walking animation)
    leg_offset = 0.2 * np.sin(frame / 20)
    ax.plot([char_x - 0.1, char_x - 0.1 + leg_offset], [char_y + 0.5, char_y], 'k-', linewidth=3)
    ax.plot([char_x + 0.1, char_x + 0.1 - leg_offset], [char_y + 0.5, char_y], 'k-', linewidth=3)

def draw_effects(ax, frame):
    """Draw special effects"""
    # Sparkle effects
    num_sparkles = 5
    for i in range(num_sparkles):
        angle = (frame + i * 72) % 360
        sparkle_x = 5 + 2 * np.cos(np.radians(angle))
        sparkle_y = 7 + 2 * np.sin(np.radians(angle))
        ax.plot(sparkle_x, sparkle_y, '*', color='gold', markersize=15, alpha=0.7)

def animate(frame):
    """Animation function"""
    ax.clear()
    ax.set_xlim(0, 10)
    ax.set_ylim(0, 10)
    ax.set_aspect('equal')
    ax.axis('off')
    
    draw_background(ax, frame)
    draw_character(ax, frame)
    draw_effects(ax, frame)
    
    # Add title
    ax.text(5, 9.5, 'Anime Video Generator', 
            ha='center', fontsize=16, fontweight='bold', color='black')
    
    return ax,

# Create animation
num_frames = 120
anim = animation.FuncAnimation(fig, animate, frames=num_frames, interval=50, blit=False)

# Save as MP4
print("Creating anime video... This may take a minute...")
anim.save('anime_video.mp4', writer='ffmpeg', fps=24, dpi=100)
print("✅ Anime video created successfully: anime_video.mp4")

plt.close()
