`#dd, #yy` Deletes/yanks # lines \
`dw, db, cw, cb, daw, caw` Deletes words \
`f<char>, t<char>, F, T` moves forward/back to character, t moves to space before char\
`;` repeats f, t, F, T \
`.` repeats previous change \
`@:` repeats command \ 
`ci<char>` deletes and inserts everything between char \
##### Set keys
`xmodmap -e 'clear Lock' -e 'keycode 0x42 = Escape` sets caps to escape key, run from command line
