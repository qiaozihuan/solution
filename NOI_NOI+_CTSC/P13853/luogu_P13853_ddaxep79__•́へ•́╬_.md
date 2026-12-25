## 思路

问一发全一，得到每个点度数。

拆位问出来每个点，相邻的点的编号之和。

然后从叶子往内分析即可。

## 实现

```cpp
#include<stdio.h>
#define N 30009
#define nc getchar
inline void read(int&x)
{
	char c=nc();for(;c<'0'||'9'<c;c=nc());
	for(x=0;'0'<=c&&c<='9';x=(x<<3)+(x<<1)+(c^48),c=nc());
}
int n,deg[N],st[N],sz;long long s[N];
main()
{
	read(n);
	printf("QUERY ");for(int i=n;i--;putchar('1'));putchar('\n');fflush(stdout);
	for(int i=1;i<=n;read(deg[i++]));
	for(int i=0;i<15;++i)
	{
		printf("QUERY ");for(int j=1;j<=n;++j)putchar(j>>i&1^'0');
		putchar('\n');fflush(stdout);
		for(int j=1,x;j<=n;++j)read(x),s[j]+=(long long)(x)<<i;
	}
	printf("ANSWER\n");
	for(int i=1;i<=n;++i)if(deg[i]==1)st[sz++]=i;
	for(int i;sz;)
	{
		i=st[--sz];
		if(!deg[i])return 0;
		printf("%d %d\n",i,s[i]);
		s[s[i]]-=i;
		if(1==--deg[s[i]])st[sz++]=s[i];
	}
}
```
