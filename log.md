## Week of 31st May 2026

Made a basic webcam program in Python with my teacher. After the session I went through the code line by on my own. With the help of Claude and some experimentatial I atchully understood what every part does.

I understood that first the code gets the camera that you are going to use, if your camera is not working it will print that you can not open camera, while it is able to recieve your camera it will get your frame, if not able to get the frame it will print that it cant your frame then it will start the camera and when you press Q it will close all the windows.

Need to figure out: waitkey(1)

## Week of 10th June 2026

Made the following programs in python this week:

### Check if a number is positive, negative or zero

### Check if any number is divisble by 5 and what is the quotient

### Compare two numbers and show which one is larger

### Check if an alphabet is a vowel or not

we would type an alphabet and check if it is a vowel then return the value

### Check how many vowels are there in a word and give the number as output


#### What was confusing
- My loop variable was named `vowel` — same as my counter. So when the loop ran, it kept overwriting the count with the loop value instead of adding to it. I thought `len` was the problem but it was actually the variable name clash.
- I was also checking `word == 'a'` instead of each character, so it was comparing the whole word to a single letter, which never worked.

def vowel(word):
  vowel=0
  for vowel in range(len(word)):
   if word=='a' or word=='i' or word=='o' or word=='e' or word=='u':
    vowel=vowel+1
  return vowel

#### What's next
- Try counting consonants the same way
- Make it work for a whole sentence, not just one word
- Maybe count how many times each vowel shows up separately


## Week of 21st June 2026

My project that i started 3 weeks ago is to make a lego ai inventry that scans and saves all lego pieces and then tells me what i can make from it.

### What I learnt

So far I have made the following code files: 

opening_the_camera.py :  i learnt about cv2 that is computer vision, waitkey that tells us how long to wait for our frame, ord that converts what i wrote to ascii, and i learnt videocapture that tells the computer which camera to use

create_a_folder.py: i learnt makedirs that creates a folder if it does not exist

saving_an_image.py: i learnt about datetime gives the computer the time with %y%M%D%H%M%S%F that is year, month, day, minute, second, and microsecond

resizing_an_image.py: i learnt about resize that resizes an image however you want, and image.shape that gets the shape of the image

### What was confusing

opening_the_camera.py: i got confused in what waitkey does.
Solution: it waits for the amount of micro seconds you give.

create_a_folder: i got confused in what makedirs  does
solution: it creates a folder if it does not exist

saving_an_image: i got confused in why we need frame 
solution: we need frame because it gets the space the camera needs

resizing_an_image: i got confused in how imwrite resizes an image
solution: it gives the name to the resized image.

### What's next

make a code to identify a lego brick with color and name

## week of 2nd july 2026

### what i learnt

average_one_channel.py: i learnt average_blue=image[:,:,0].mean() that gets the average blue in every pixel

CTD.py: i learnt image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB) that converts BGR(blue, green, red) into RGB(red, green, blue)

color.py: 

max = ("", 0)

for k,v in count.items():
    if v > max[1]:
        max = (k, v)

print(f'The color which has the most frequency in the image is {max[0]} which occured {max[1]} time(s).')

i learnt that in this code it get the number of times something has come

 ### what i found confusing

average_one_channel.py: i didnt find anything confusing

CTD.py:i got confused in what  return (red_average, green_average, blue_average) does
solution: it returns the value for when ever they use the vari again

color.py:i got confused in what image = cv2.imread("apple.png") does
solution: it reads the image

### whats next

make a code to give a name to the Lego brick

## week of 1st augast 2026

### what i learnt

gui.py: i learnt how to make a file and how to find the most dominant colour 

oops.py: i learnt classes and objects

### what i found confusing

gui.py: i found clusters and uploading files confusing
solution: uploading files is just making them and cluster is a variable

oops.py: i did not find anything confusing

### whats next

how to make classes and objects for lego pieces

## week of 16th augast 2026

### what i learnt

contours.py: i learnt contours

15 yolo.py: i learnt yolo

16 yolo.py: i learnt how to make yolo code smaller

### 
what i found confusing

contours.py: i found nothing confusing
solution: 

15 yolo.py: i found nothing confusing
solution:

16 yolo.py: i found continue confusing
solution:it will skip thar thing

### whats next

how to make the computer understand what is a lego piece

## 23rd november 2026

### Initiated Parallel Prediction Retries

This function executes 4 parallel/concurrent Brickognize requests using ThreadPoolExecutor. 
A threadpoolexecuter is a kind of person who tells which thread to do what like a cricket captain tell the team who to bowl.

### What it is a Thread?
a thread in Python is a flow of execution inside your program that lets your code do multiple tasks at the same time.

#### Single Threaded: <>

A single treaded programme is not that good since you wont be able to do mamy things at the same time.

#### Multi Threaded: <>

A multi threaded programme is better since you can do much more things together.

**Demystified Buzzwords: ThreadPoolExecutor, Thread, Concurrent**
  
### Plan for the Next Day: Completing the Retry Feature

For completeing the feture we will first need to fix the positening of the button and make it work.

### Assignment: Research, learn and explain Context management in your own words (Not taught in class).