# Code Headers
I have worked off of the default skeleton code provided as a part of Task 6. But have wrapped multiple parts of it with my own code to more simply describe my intentions. Here I describe some of the key files that are present.

## lcd.h
An LCD drawing library designed by Steve Gunn.
This is how I write characters to the screen, using the font described in the font.h file, and based off of the constants described in ili934x.h.
I have added some extra methods to this library to for use with higher layers:
`void display_string_preserve_xy(char *str, uint16_t x, uint16_t y);`
