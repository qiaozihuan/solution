

注意当 `n>21` 时无解（即输出 `NO`）

`f[S]` 表示当前的字母集合为 `S` 时满足阶乘字符串时的最后一个字母的位置。

`nxt[i][j]` 表示以 `i+1` 开始的第一个 `j` 字母出现的位置。

所以转移为 

```cpp
f[S+(1<<i)]=max(f[S+(1<<i)],nxt[f[S]][i])
```

最后判断 `f` 是否满足条件即可，代码如下：

```cpp
#include<cstdio>
#include<iostream>
#include<cstring>
using namespace std;
const int N=(1<<21)+1,INF=2147483647;
char s[460];
int T,n,f[N],nxt[460][27];
bool check(){
	scanf("%d%s",&n,s+1);
	if(n>21)return false;
	int len=strlen(s+1);
	for(int i=0;i<n;i++)
		nxt[len][i]=INF;
	for(int i=len;i>=1;i--){
		for(int j=0;j<n;j++)
			nxt[i-1][j]=nxt[i][j];
		nxt[i-1][s[i]-'a']=i;
	}
	for(int i=0;i<(1<<n);i++)
		f[i]=0;
	for(int S=0;S<(1<<n);S++){
		if(f[S]==INF)return 0;
		for(int i=0;i<n;i++)
			if(!(S&(1<<i)))
				f[S+(1<<i)]=max(f[S+(1<<i)],nxt[f[S]][i]);
	}
	return f[(1<<n)-1]!=INF;
}
int main(){
	scanf("%d",&T);
	while(T--){
		if(!check())printf("NO\n");
		else printf("YES\n");	
	}
}
```
