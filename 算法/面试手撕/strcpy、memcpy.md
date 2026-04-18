## strcpy程序实现
```cpp
#include <iostream>  
using namespace std;  
  
char* my_strcpy(char* dest,char* src){  
    char* d = (char*)dest;  
    char* s = (char*)src;  
        while(*s != '\0'){  
	        *(d++) = *(s++);  
    }  
    *d = *s;  
    return dest;  
}  
  
int main()  
{  
    char s1[20] = "hello world";  
    char s2[20];  
    my_strcpy(s2,s1);  
    cout << s2 << endl;  
        system("pause");  
    return 0;  
}
```
## memcpy程序实现
```cpp
char* my_memcpy(void* dest,void* src,size_t n){
	char* d = (char*) dest;
	char* s = (char*) src;
	
	if(d > s && d < s + n){
		d += n;
		s += n;
		while(n--){
			*(--d) = *(--s); //考虑可能会有重叠的情况，这种情况需要倒过来赋值，防止覆盖
		}
	}
	else{
		while(n--){
			*(d++) = *(s++);
		}
	}
	return (char*)dest;
}
```