经过我自己手玩一下，发现字符串 $S$ 的长度至少要是 $n(n-1)+1$ 才有可能有解。可是数据范围告诉我们字符串 $S$ 的长度最多为 `450`，也就是说 $n>21$ 时一定无解。

那么这个数据范围就可以进行状压 DP 了。

## DP

设 $s$ 是个二进制数，它第 $i$ 位代表第 $i$ 个字母取不取

如：`101` 代表 `ac`，`111` 代表 `abc`。

这样，$s$ 就能表示一个字符串了。

设 $f_s$ 为满足 $s$ 表示的字符串的全排列都在字符串 $S$ 的前缀的子序列的最小长度。

$nxt_{i,j}$ 代表在字符串 $S$ 中第 $i$ 个位置后第一次出现字符 $j$ 的下标。

那么就很好转移了：$f_{s|2^i}=\max(f_{s|2^i},nxt_{f_s,i})$。

## Code
```cpp
#include<bits/stdc++.h>
#define max(a,b) (a>b)?a:b

const int N=450,INF=2147483647;

int n,T,len,nxt[N+5][26+5],f[(1<<21)+1];
char str[N+5];

bool check(){
	int m=strlen(str+1);
	for(int i=0;i<n;i++) nxt[m][i]=INF;
	for(int i=m;i;i--){
		for(int j=0;j<n;j++) nxt[i-1][j]=nxt[i][j];
		nxt[i-1][str[i]-'a']=i;
	}
	for(int i=0;i<(1<<n);i++) f[i]=0;
	bool flag=false;
	for(int s=0;s<(1<<n);s++){
		if(f[s]==INF) return false;
		for(int i=0;i<n;i++) if(!(s&(1<<i))) f[s|(1<<i)]=max(f[s|(1<<i)],nxt[f[s]][i]);
	}
	return f[(1<<n)]!=INF;
}

int main(){
	scanf("%d",&T);
	while(T--){
		scanf("%d%s",&n,str+1);
		if(n>21){
			printf("NO\n");
			continue;
		}
		if(check()) printf("YES\n");
		else printf("NO\n");
	}
}
```
