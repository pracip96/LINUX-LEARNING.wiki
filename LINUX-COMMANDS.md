Welcome to the LINUX-LEARNING wiki!
**Commands on LINUX**
**pwd** : prints present work directory

****ls****: list contents in directory

ls -l ( LONG LIST, PROVIDE MORE DETAILS files/access/ownsership)

ls -a (TO view hidden files): We notice two files represent . and .. (. refers CWD and .. refers WD above he CWD)

ls -lt

ls -ltr

******mkdir******: make directory

_Example_: mkdir Asia ( Creates one folder)

_Example_: mkdir A B C (Creates three folders)

_Example_: mkdir India/Mumbai (Creates Mumbai under already created India directory)

**Example**: mkdir -p India/Mumbai (Creates Mumbai under India directory)

**cd**: Change Directory

<img width="617" alt="image" src="https://github.com/user-attachments/assets/f57ff5c4-2681-4a8f-9381-03757b1f0cd6">

**ABSOLUTE & RELATIVE PATH**
Absolute Path: Location of Path from the ROOT Directory(ROOT Directory denoted by a / and top most directory)

<img width="569" alt="image" src="https://github.com/user-attachments/assets/9379f79d-735d-454f-9f73-5c1c535458cc">

pwd: /home/michael

ABSOLUTE PATH: /home/michael/Asia

RELATIVE PATH: Path in relation to present working directory (cd Asia)

pushd: Remembers the CWD before changing to the directory specified in the cmd argument
pushd and popd work together
pushd: /home/var/log , popd: /home/var

<img width="629" alt="image" src="https://github.com/user-attachments/assets/feb0b13e-c352-453e-8988-545e08e108b2">

mv /home/m/e/morocco /home/m/a/m ===> mv sourcedir destinationdir  (Absolute Path)

mv e/morocco a/ (RELATIVE PATH)

**CORRECTING DIRECTORY NAME**

mv asia/india/munbai asia/india/mumbai

**COPY FILE FROM ONE DIRECTORY TO ANOTHER**

cp asia/india/mumbai/city.txt africa/egypt/cairo

**REMOVE A FILE FROM DIRECTORY**

rm e/uk/lon/ton.txt

**CAT CMD**

cat /asia/india/mumbai/city.txt

**TOUCH CMD**

touch /home/mi/asia/china/country.txt (CREATES EMPTY FILE)

**PAGERS**

more newfile.txt (View contents in a scrollable manner)  and less commands

<img width="418" alt="image" src="https://github.com/user-attachments/assets/5584ef63-1389-42e8-ab13-ed700e9f0bdf">

 
