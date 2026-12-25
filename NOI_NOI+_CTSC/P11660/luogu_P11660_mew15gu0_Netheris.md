首先发现 $b$ 比较小，可以对于所有的 $b$ 都进行预处理。

有区间询问，我们还要对于每个 $b$ 都进行预处理，而且 $n\times b$ 已经是一个不小的数了，考虑用分块维护。

对于 $\left\lfloor\frac{x+a}{b}\right\rfloor$ 这个式子，我们发现 $a$ 是可以先对 $b$ 进行取模的。然后 一个数 $x$ 除以 $b$ 的取值就两种，一种是 $\left\lfloor\frac{x}{b}\right\rfloor$，另一种是 $\left\lfloor\frac{x}{b}\right\rfloor+1$。分别对应 $a$ 的两个区间。

于是我们可以直接分块预处理，我们设 $f_{i,b,a}$ 表示在 $i$ 这个块中，$b,a$ 分别对应原式子中的参数的答案，预处理时只用差分一下，再加一下前缀和即可。

设 $B$ 为块长，时间复杂度为 $O(nb+\frac{n}{B}b^2+q(\frac{n}{B}+B))$，空间复杂度为 $O(\frac{n}{B}b^2)$。

我的代码在 $B=500$ 跑的最快。

```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
bool st;
const int Maxn=1e5+5,B=500,N=Maxn/B+5;
int n,q;
int a[Maxn];
int f[N][505][505];
inline void add(int id,int b,int l,int r){
	if(l>r)return;
	f[id][b][l]++;f[id][b][r+1]--;
}
inline int getr(int x,int b){
	return b-(x%b)-1;
}
inline int getl(int x,int b){
	return b-(x%b);
}
inline void work(int id,int x,int y,int b){
	if(x/b==y/b)add(id,b,0,min(getr(x,b),getr(y,b))),add(id,b,max(getl(x,b),getl(y,b)),b-1);
	if(x/b+1==y/b)add(id,b,getl(x,b),getr(y,b));
	if(x/b==y/b+1)add(id,b,getl(y,b),getr(x,b));
}
bool en;
int main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	cerr<<(&st-&en)/1024.0/1024.0<<'\n';
	n=read();q=read();
	for(int i=1;i<=n;i++)a[i]=read();
	for(int i=0;i*B<=n;i++){
		for(int j=max(1,i*B);j<(i+1)*B;j++)
			for(int b=1;b<=500;b++)work(i,a[j-1],a[j],b);
		for(int b=1;b<=500;b++)
			for(int j=1;j<b;j++)f[i][b][j]+=f[i][b][j-1];
	}
	int last=0;
	while(q--){
		int l=(read()^last),r=(read()^last),A=(read()^last),b=(read()^last);
		A%=b;last=0;
		for(int i=l+1;i<=r;){
			while(i%B==0&&i+B-1<=r){
				last+=f[i/B][b][A];
				i+=B;
			}if(i>r)break;
			last+=((a[i-1]+A)/b==(a[i]+A)/b);
			i++;
		}printf("%d\n",last);
	}
	return 0;
}

```
