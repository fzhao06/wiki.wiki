`#include <time.h>`  
`char buffer[100];`  
`time_t cur_time = time(NULL);`  
`strftime (buffer, 100, "%Y-%m-%d %H:%M:%S.000", localtime(&cur_time));`  
`printf("%s\n", buffer);`  