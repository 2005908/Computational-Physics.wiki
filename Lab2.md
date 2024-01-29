# Summary

## Setting up plots

We can easily plot things using the information given in this session. The basic bones of any plot consist of the following:
```python
plt.figure()
plt.plot(x,y,color="")
plt.xlim()
plt.ylim()
plt.xlabel()
plt.ylabel()
```

We can also do things like invert axis using: 
```python
ax.invert_yaxis()
ax = plt.gca()
ax.invert_xaxis().
```
Another useful command is: 
```python
c = np.polyfit(hertz,volts,1)
```
## Reading in data
```python
We read in values from the internet or any database using the command:
!wget ##
we can check contents of our current directory using:
!ls
We read in our data using:
star_data = np.loadtxt('stars.txt')
temp = star_data[:,0]
mag = star_data[:,1]
```
## Random arrays
Creating random arrays are very useful and our done by the following ways:
```python
x = np.arange(0, 10, 2)
x2 = np.arange(0, 2*np.pi, 0.063)
theta = np.linspace(0,2*np.pi,200)
```