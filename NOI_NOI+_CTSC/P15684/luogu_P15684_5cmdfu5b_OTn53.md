先考虑 $n=3$，如果随机询问的话期望 $2$ 次即可完成题目想要的结果。

如果 $n>3$ 我们考虑先通过一些方法求出孔洞在哪里，然后直接构造出来。

具体的，我么使用一次询问讲 $(3,3)$ 涂成黑色，然后看回答，如果直接满足就退出，否则我们可以通过回答来确定这个 $3\times 3$ 到底哪里有孔洞。

知道了这个，我们如何直接构造呢，考虑我们讲行号最大，行好像同时列号最大的孔找出来，显然他的下边和右边不可能存在孔洞，那么我们直接一个一个满足，如果不满足修改这个位置的黑白色即可。

这个期望是 $666$ 次即可跑完，题目 $999$ 次何意味，但是由于 $n=3$ 有随机化，如果全是 $n=3$ 的话会跑个 $670$ 左右。

```cpp
#include<bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
inline int read(){
	char c=getchar();
	int f=1,ans=0;
	while(c<48||c>57) f=(c==45?f=-1:1),c=getchar();
	while(c>=48&&c<=57) ans=(ans<<1)+(ans<<3)+(c^48),c=getchar();
	return ans*f;
}
mt19937 rng(time(0));
inline void solve(){
	int n=read();
	if (n==3){
		while(1){
			vector<vector<int>>a(4,vector<int>(4,0)); 
			for (int i=1;i<=3;i++,puts("")) for (int j=1;j<=3;j++) a[i][j]=rng()%2,putchar(a[i][j]^48);fflush(stdout);
			string s;cin>>s;
			if (s[0]=='C') return ;
			char Tmp;cin>>Tmp;
		}
	}
	vector<vector<int>>a(n+1,vector<int>(n+1,0)),b(n+1,vector<int>(n+1,0)),tmp(n+1,vector<int>(n+1,0));
	vector<vector<int>>c(n+1,vector<int>(n+1,-1));
	a[3][3]=1;for (int i=1;i<=n;i++,puts("")) for (int j=1;j<=n;j++) putchar(a[i][j]^48);fflush(stdout);
	string s;cin>>s;if (s[0]=='C') return ;char Tmp;
	for (int i=1;i<=n-2;i++) for (int j=1;j<=n-2;j++) cin>>Tmp,b[i][j]=(Tmp^48);
	for (int i=1;i<=3;i++) for (int j=1;j<=3;j++){
		int tmpx,tmpy;
		for (int x=1;x<=3;x++) for (int y=1;y<=3;y++) if (a[x+i-1][y+j-1]) tmpx=x,tmpy=y;
		tmp[tmpx][tmpy]=b[i][j];
	}
	int x,y;
	for (int i=1;i<=3;i++) for (int j=1;j<=3;j++) if (tmp[i][j]) x=i,y=j;
	for (int i=1;i<=n-2;i++) for (int j=1;j<=n-2;j++){
		int cnt=0;
		for (int x=1;x<=3;x++) for (int y=1;y<=3;y++) if (c[i+x-1][j+y-1]==-1) c[i+x-1][j+y-1]=0;
		for (int x=1;x<=3;x++) for (int y=1;y<=3;y++) if (tmp[x][y]) cnt+=c[i+x-1][j+y-1]==1;
		if (cnt&1^1) c[i+x-1][j+y-1]^=1;  
	}
	for (int i=1;i<=n;i++,puts("")) for (int j=1;j<=n;j++) putchar(c[i][j]^48);fflush(stdout);cin>>s;
}
main(){
	int T=333;
	while(T--) solve(); 
    return 0;
}
```
