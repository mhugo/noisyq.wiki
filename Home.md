Welcome to the noisyq wiki!

# bpm / beat / step / bar / sequence clarification

bpm = beat per minute. By convention, number of quarter notes per minute.

time signature: ex. 4/4, 6/8, etc. Define what a "bar" contains: the lower number defines the unit of time (4 = quarter note, 2 = half note, etc.); the upper number defines the number of such units a bar contains. This is just a logical view to group notes in bars.

Example in Bitwig:

4/4

1 bar = 4 quarter notes

![image](https://github.com/mhugo/noisyq/assets/1618556/f4044fe1-174e-4879-8b6c-4930f4ff321b)

4/8

When changing a 4/4 pattern to 4/8, the speed of play does not change, only the horizontal "scale" is changed

![image](https://github.com/mhugo/noisyq/assets/1618556/b02cbcdc-0af2-469c-bdae-de1aae5c77d7)


sequence = a sequence of bars

step = comes from the "step sequencer" where time is divided into regular steps. We could define 1 step = the lower part of the time signature (4 by default)