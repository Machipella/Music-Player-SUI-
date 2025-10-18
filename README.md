# Music-Player-SUI-
Simple user interphase for a music player program(not the full version).
print("MyPod Music Player")
import time
print("Version 1.0.0")
print("Developed by GoShode Inc.")
print("© 2025   GoShode Inc. All rights reserved.")
print("Visit us at www.goshode.com")
input("Press Enter to play music...")
time.sleep(2)
print("Press 1 to Play")
print("Press 2 to Pause")
print("Press 3 to Exit")
print("Press anything else to return to the main menu")
choice = input("Enter your choice: ")
if choice == '1':
    print("Music is now playing...")
elif choice == '2':
    print("Music is paused.")
elif choice == '3':
    print("Exiting the music player. Goodbye!") 
else:
    print("Returning to the main menu...")



