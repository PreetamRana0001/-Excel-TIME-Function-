# ⏰ Excel TIME Function  

The **TIME** function in Excel allows you to build a valid time value by combining **hours, minutes, and seconds**.  
It is widely used in **scheduling, time tracking, and time-based calculations**.  

## 📌 Syntax  
```excel
=TIME(hour, minute, second)

# Example

=TIME(12, 30, 0)   
// Returns 12:30 PM  

=TIME(18, 45, 30)  
// Returns 6:45:30 PM  

=TIME(25, 10, 0)   
// Returns 1:10 AM (next day, since 25 → 24+1 hour)  

=TIME(9, 75, 0)    
// Returns 10:15 AM (75 minutes → 1 hour + 15 minutes)

# 📊 Practical Use Cases

=TIME(A2, B2, C2)  
// Combines values from columns A (hour), B (minute), and C (second)


