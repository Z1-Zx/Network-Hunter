#You Can Use This Tool To Know Ur NetWork Online Device
#How This script Is Going Pinging All Ur NetWork Device Its So Simple To Use
#How You Can Use It Just Add In The Target Your Network Ip Example 431.454.x
#How You Can Know It If You Was Linux Type In The Terminal Ip Addr Show And If You Was Windows Type In The Command Prompt ifconfig
import time
import sys
import os
import platform
import subprocess
GREEN = "\033[92m"
RED = "\033[91m"
BLUE = "\033[94m"
PURPLE = "\033[95m"
YELLOW = "\033[93m"
ORANGE = "\033[33m"
RESET = "\033[0m"
command = "cls" if os.name == "nt" else "clear"
os.system(command)


banner = f"""{GREEN}
⠀⠀⠀⠀⠀⠀⠀⣴⣾⣿⣿⣦⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠀⠐⣿⣿⣿⣿⣿⠃⠀⣀⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⠀⠀⠀⠀
⠀⠀⠀⠀⣠⣶⣾⣿⣿⣿⣿⣿⣦⣼⣿⣶⣶⣾⣶⣶⣶⣶⣶⣶⣶⠿⠦⠤⠤⠴
⠀⠀⠀⣾⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⠿⣿⡟⢋⣽⡿⠋⠁⠀⠀⠀⠀⠀⠀⠀
⠀⠀⢀⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣧⣄⣩⣵⣿⡿⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⢸⣿⣿⣿⣿⣿⣿⣿⣿⣿⠻⣿⣿⣿⣿⣿⡿⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⢠⣷⣾⣿⣿⣿⣿⣿⣿⣿⣿⣿⣾⣿⣿⣿⡏⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⠇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠻⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⣿⢿⣿⣿⣿⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠠⣿⣿⣿⣿⣿⣿⣿⠿⠛⠁⢸⣿⣿⡏⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⣿⣿⣿⣿⣿⡏⠀⠀⠀⠀⢸⣿⡟⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠸⣿⣿⣿⣿⣿⠀⠀⠀⠀⠀⠿⢿⣿⣦⣀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
 ⠀⠻⣿⣿⡿⠃⠀⠀⠀⠀⠀⠀⠀⠈⠉⠉⠀⠀⠀
"""
print(banner)
print(f"{GREEN}Welcome To Network-Hunter\n{RESET}")
def ping(ip):
    system = platform.system().lower()

    if system == "windows":
        command = f"ping -n 1 -w 100 {ip}"
    else:
        command = f"ping -c 1 {ip}"

    output = subprocess.getoutput(command)

    if "TTL=" in output:
        return True
    return False


def clear_screen():
    command = "cls" if os.name == "nt" else "clear"
    os.system(command)



def loading():
    for i in range(5):
        for dots in ["", ".", "..", "..."]:
            sys.stdout.write(f"\r{BLUE}Running NetWork-Hunter{dots}{RESET}")
            sys.stdout.flush()
            time.sleep(0.5)
    sys.stdout.write("\r" + " " * 40 + "\r")
    sys.stdout.flush()
    sys.stdout.write("\r" + " " * 30 + "\r")
    sys.stdout.flush()


def scan_network(network):
    clear_screen()
    loading()
    clear_screen()

    for i in range(1, 255):
        ip = f"{network}.{i}"

        if ping(ip):
            print(f"{GREEN}[+] Device found: {ip}{RESET}")

network = input("Enter your target: ")
scan_network(network)
