### 2018-05-13

Trouble with multiple listeners being added due to button bounce. These cheap buttons have seriously gnarly bounce issues. Increasing debounce to 20ms helps, though some now have to be held down well after the tactile 'click'. Also going to remove listener during dispensing phase which should have been done anyway, but it will likely help this issue as well.