# Solution
区间 dp 以及预处理部分其他题解已经讲的很清楚了，这里给出一个使用 kmp 的判断两个字串是否相等的做法。这个通常的做法是使用字符串哈希，但是我考场上写了 kmp 的暴力，也没想到字符串哈希的做法，后面自己琢磨出了一个很奇葩的 kmp 做法。

我们需要预处理出原串的一个字串他向左/右一步能扩展的最大长度 $L/R_{i,j}$，然后我们需要实现快速判断两个字符串是否完全相等，这个怎么使用 kmp 去做呢。如果暴力跳 fail 的话，时间复杂度爆炸。但是我突然想到，如果$S_{i,j}$ 能向左扩展到 $x$ 的长度，那么它能继续扩展到 $x+1$ 的充要条件是 $S_{i-x-1,j}$ 的长度小于等于一半的 maxborder 的长度 $y$ 等于 $x+1$，对于向右扩展也是同理。
::::info[Proof]{open}
考虑反证法。

如果 $y$ 小于 $x+1$，显然不能扩展。

如果长度 $y$ 大于 $x+1$，那么 $x+1$ 这个点会提前被 $S_{i,j-(y-(x+1))}$ 扩展到，所以说这一情况是不可能发生的。
::::
那我们只需要使用[动物园](https://www.luogu.com.cn/problem/P2375)的解法，来用 kmp 求出每个子串的 $y$，然后就能愉快的求出 $L/R$ 了。
# Code
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace IO{
#define gc getchar
#define pc putchar
#define ps puts
	inline int in(){
		int x=0,f=1;
		char c=gc();
		for(;!isdigit(c);c=gc())if(c=='-')f=-1;
		for(;isdigit(c);c=gc())x=x*10+(c-'0');
		return x*f;
	}
	inline void out(int x){
		if(x<0)pc('-'),x=-x;
		if(x>=10)out(x/10);
		pc(x%10+'0');
	}
	inline void outsp(int x){out(x),pc(' ');}
	inline void outln(int x){out(x),ps("");}
}
using namespace IO;
const int N=5005;
int n,m,fa[N],mx[N][N],L[N][N],R[N][N],f[N][N];
char s[N],t[N];
void upd(int &x,int y){x=~x?min(x,y):y;}
bool match(int l,int r){
	for(int i=l,j=1;i<=r;i++,j++)if(s[i]!=t[j])return 0;
	return 1;
}
int main(){
	scanf("%s%s",s+1,t+1),n=strlen(s+1),m=strlen(t+1);
	for(int i=1;i<=n;i++){
		fa[i]=0;
		for(int j=i+1,x=0;j<=n;j++){
			while(x&&s[i+x]!=s[j])x=fa[i+x-1];
			x+=s[i+x]==s[j],fa[j]=x;
		}
		mx[i][i]=0;
		for(int j=i+1,x=0;j<=n;j++){
			while(x&&s[i+x]!=s[j])x=fa[i+x-1];
			x+=s[i+x]==s[j];
			while(x*2>(j-i+1))x=fa[i+x-1];
			mx[i][j]=x;
		}
	}
	for(int i=1;i<=n;i++)for(int j=i,x=0;j<=n;j++){
		while(x<i-1&&mx[i-x-1][j]==x+1)x++;
		L[i][j]=x;
	}
	for(int j=1;j<=n;j++)for(int i=j,x=0;i>=1;i--){
		while(x<n-j&&mx[i][j+x+1]==x+1)x++;
		R[i][j]=x;
	}
	for(int i=1;i<=n;i++)for(int j=i;j<=n;j++)f[i][j]=-1;
	f[1][n]=0;
	for(int l=n-1;l>=1;l--)for(int i=1,j=l;j<=n;i++,j++){
		if(~f[i-L[i][j]][j])upd(f[i][j],f[i-L[i][j]][j]+1);
		if(~f[i][j+R[i][j]])upd(f[i][j],f[i][j+R[i][j]]+1);
	}
	int ans=-1;
	for(int i=1,j=m;j<=n;i++,j++)if(match(i,j))upd(ans,f[i][j]);
	out(ans);
}
```
