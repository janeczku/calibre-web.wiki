Software: Linux Mint 19.3 Tricia ( Ubuntu )
Calibre-web folder in folder /home
Python 3.6 installed

Before installing calibre-web we have to install several components: python3-pip, python3-dev, setuptools, wheel.

1 - We open a terminal inside the caliber-web directory

2 - We run the following at the terminal:

    - sudo apt install python3-venv python-3-pip

    - sudo apt install python3-dev

    - python3 -m pip install --upgrade setuptools

    - python3 -m pip install wheel

3 - We execute the installation of calibre-web:

    - python3 -m pip install --system --target vendor -r requirements.txt

4 - We run calibre-web:

    - python3 cps.py

DANGER: Never close the terminal

5 - Launch web browser and write http://localhost:8083
    Default admin login:
    Username: admin
    Password: admin123

6 - Calibre-web running

Important: If we turn on or reboot Linux Mint we have to open a terminal inside the calibre-web directory and run: python3 cps.py

DANGER: Never close the terminal


