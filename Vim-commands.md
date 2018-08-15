`#dd, #yy` Deletes/yanks # lines \
`dw, db, cw, cb, daw, caw` Deletes words \
`;` repeats f, t, F, T \
`.` repeats previous change \
`@:` repeats command \ 
`ci" (or ( <), di"` deletes and inserts everything between char \
`di"vhp` removes parentheses/quotes/brackets \
##### Movement
`f<char>, t<char>, F, T` moves forward/back to character, t moves to space before char\
`zz, zt, zb` moves current line to middle, top, bottom \
##### Block commands
`cis, dis` deletes block \
`<Ctrl V> I` any changes after <esc> will be applied to all lines \
##### Set keys
`xmodmap -e 'clear Lock' -e 'keycode 0x42 = Escape` sets caps to escape key, run from command line
