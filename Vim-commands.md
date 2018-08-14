`#dd, #yy` Deletes/yanks # lines \
`dw, db, cw, cb, daw, caw` Deletes words \
`f<char>, t<char>, F, T` moves forward/back to character, t moves to space before char\
`;` repeats f, t, F, T \
`.` repeats previous change \
`@:` repeats command \ 
`ci" (or ( <), di"` deletes and inserts everything between char \
`di"vhp` removes parentheses/quotes/brackets \
`cis, dis` deletes block \
`zz, zt, zb` moves current line to middle, top, bottom \
##### Set keys
`xmodmap -e 'clear Lock' -e 'keycode 0x42 = Escape` sets caps to escape key, run from command line
