# EXNO-5-DS-DATA VISUALIZATION USING MATPLOT LIBRARY

# Aim:
  To Perform Data Visualization using matplot python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
 Include the necessary coding and corresponding screenshots
```
import seaborn as sns 
import matplotlib.pyplot as plt 
#Line Plot: 
marks=[13,45,63,78] 
student=['ABC','QOR','EFB','TOB'] 
plt.plot(marks,student) 
plt.xlabel('Marks') 
plt.ylabel('Student name') 
plt.show() 

```
<img width="1096" height="697" alt="image" src="https://github.com/user-attachments/assets/2f762cdf-218d-448c-8dec-8190401d5d31" />


```
student=['A','B','C','D'] 
attendence=[90,85,73,88] 
plt.plot(attendence,student) 
plt.xlabel('Attendence') 
plt.ylabel('Student name') 
plt.show()

```
<img width="972" height="706" alt="image" src="https://github.com/user-attachments/assets/60d0e710-e1a7-42fb-bfae-1f73d6ca10f1" />

#Scatter Plot 
```
#Scatter Plot 
x=[10,20,30,40,50] 
y=[100,200,300,400,500] 
plt.scatter(x,y,label='stars',color='green',marker='*',s=30) 
plt.show() 

```

<img width="1041" height="637" alt="image" src="https://github.com/user-attachments/assets/08fc17ce-189f-417c-8397-30d8a14be0fa" />


```
x=np.arange(0,15) 
y=np.arange(0,15) 
x
y 
plt.scatter(x,y,c='r') 
plt.xlabel('X axis') 
plt.ylabel('y axis') 
plt.title('Scatter plot') 
plt.show()
```

<img width="931" height="711" alt="image" src="https://github.com/user-attachments/assets/f1944c87-a7a6-4a12-b2c8-0558d8443425" />


#Pie Chart 
```

act=['eat','sleep','work','play'] 
slices=[3,7,8,6] 
color=['r','y','g','b'] 
plt.pie(slices,labels=act,colors=color,startangle=90,shadow=True,explode=(0.1,0.1,0.1,0.1),radius=1.2,autopct='%1.1f%%') 
plt.legend() 
plt.show() 

```

<img width="870" height="647" alt="image" src="https://github.com/user-attachments/assets/58200a98-cfc0-45ba-98e0-ff7c8ef68152" />



```
feedback=['Good','excellent','Perfect','Ok'] 
slices=[4,10,3,8] 
color=['y','r','b','g'] 
plt.pie(slices,labels=feedback,colors=color,startangle=90,shadow=True,explode=(0.1,0.1,0.1,0.1),radius=1.2,autopct='%1.1f%%') 
plt.legend() 
plt.show()
```

<img width="732" height="636" alt="image" src="https://github.com/user-attachments/assets/5f598ff3-4357-498c-b6ad-7a379b29f3a0" />


#Area Chart: 
```
x = [1, 2, 3, 4, 5] 
y1 = [10, 12, 14, 16, 18] 
y2 = [5, 7, 9, 11, 13] 
plt.fill_between(x, y1, color='blue')
plt.fill_between(x, y2, color='green') 
plt.plot(x, y1, color='red') 
plt.plot(x, y2, color='black') 
plt.legend(['y1','y2']) 
plt.show()

```

<img width="961" height="655" alt="image" src="https://github.com/user-attachments/assets/30f5db39-18c9-4681-89f4-0aa4b536fd38" />



#Bar Chart: 
```
height = [10, 24, 36, 40, 5] 
names = ['one', 'two', 'three', 'four', 'five'] 
c1=['red', 'green'] 
c2=['b', 'g'] 
plt.bar (names, height, width=0.8, color=c1) 
plt.xlabel('x - axis') 
plt.ylabel('y - axis') 
plt.title('My bar chart!') 
plt.show()
```


<img width="995" height="722" alt="image" src="https://github.com/user-attachments/assets/ef28d51d-24e1-4276-991b-d3c3569c127b" />

#Histogram: 
```
x = [2,1,6,4,2,4,8,9,4,2,4,10,6,4,5,7,7,3,2,7,5,3,5,9,2,1] 
plt.hist(x, bins = 10, color='pink', alpha=0.5) 
plt.show()
```


<img width="905" height="677" alt="image" src="https://github.com/user-attachments/assets/6866b001-c428-4916-a1bf-404ecd0c4400" />



#Box Plot: 

```
np.random.seed(0) 
data=np.random.normal(loc=0, scale=1, size=100) 
data 
fig, ax= plt.subplots() 
ax.boxplot(data) 
ax.set_xlabel('Data') 
ax.set_ylabel('Values') 
ax.set_title('Box Plot')

```

<img width="1072" height="750" alt="image" src="https://github.com/user-attachments/assets/0f96ecc0-e1f4-4350-9204-ed10f57a95d0" />


# Result:
 Include your result here
