模拟赛光证明了，代码没调完呜呜呜。

首先，假设 $mp[x][y]$ 表示第 $x$ 行，第 $y$ 列的颜色，则题目的要求可以转化为 

$$mp[x][y]\oplus mp[x][y-1]\oplus mp[x-1][y]\oplus mp[x-1][y-1]=1$$


其中 $\oplus $ 表示按位异或。

## 暴力
然后注意到如果一个 $2\times 2$ 的方格中，有三个已经确定颜色了，另外的一个的颜色可以直接确定。我们根据这个可以写出暴力代码，枚举第一行和第一列的颜色，复杂度 $\Theta(2^{n+m})$。
::::info[暴力代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define R(x) x=read()
using namespace std;
inline int read() {
	int x=0,y=1;
	char e=getchar();
	while(e<'0'||e>'9') {
		if(e=='-')y=-1;
		e=getchar();
	}
	while(e>='0'&&e<='9') {
		x=(x<<1)+(x<<3)+(e^'0');
		e=getchar();
	}
	return x*y;
}
int n,m,k,ans;
int mp[130][130],a[130][130];
signed main() {
	R(n),R(m),R(k);
	memset(mp,-1,sizeof mp);
	for(int i=1; i<=k; ++i) {
		int R(x),R(y),R(c);
		mp[x][y]=c;
	}
	for(int i=0; i<(1<<m); ++i) {
		for(int j=0; j<(1<<n); ++j) {
			if((i&1)!=(j&1))continue;
			int fl=1;
			for(int x=1; x<=n; ++x) {
				if(mp[1][x]!=-1&&(i>>(x-1)&1)!=mp[1][x]) {
					fl=0;
					break;
				}
				a[1][x]=(i>>(x-1)&1);
			}
			if(!fl)continue;
			for(int y=1; y<=m; ++y) {
				if(mp[y][1]!=-1&&(j>>(y-1)&1)!=mp[y][1]) {
					fl=0;
					break;
				}
				a[y][1]=(j>>(y-1)&1);
			}
			if(!fl)continue;
			for(int x=2; x<13; ++x) {
				for(int y=2; y<13; ++y) {
					a[x][y]=mp[x][y];
				}
			}
			for(int x=2; x<=n&&fl; ++x) {
				for(int y=2; y<=m&&fl; ++y) {
					int s=a[x-1][y]+a[x][y-1]+a[x-1][y-1];
					a[x][y]=(s&1)^1;
					if(mp[x][y]!=-1&&mp[x][y]!=a[x][y]) fl=0;
				}
			}
			if(fl)++ans;
		}
	}
	cout<<ans<<"\n";
	return 0;
}
```
::::
接下来我们考虑正解。注意到 $n,m$ 比较大，所以我们必须把 $mp[x][y]$ 颜色转化为更加好处理的条件。我们不妨看一下题目要求的公式有什么性质。

先说结论，当 $x$，$y$ 中至少有一个是奇数时，$mp[x][y]=mp[x][1]\oplus mp[1][y]\oplus mp[1][1]$。

当 $x$，$y$ 全是偶数时，$mp[x][y]=mp[x][1]\oplus mp[1][y]\oplus mp[1][1]\oplus 1$。
## 证明
我们代入 $(x-1,y)$。
$$mp[x-1][y]\oplus mp[x-2][y]\oplus mp[x-1][y-1]\oplus mp[x-2][y-1]=1$$

与最初的公式联立，可以得到：

$$
mp[x-2][y]\oplus mp[x-2][y-1]=mp[x][y]\oplus mp[x][y-1]
$$

如果 $x$ 为奇数，那么可以一直迭代这个式子。

$$mp[1][y]\oplus mp[1][y-1]=mp[x][y]\oplus mp[x][y-1]$$

然后我们稍微移一下项。

$$mp[x][y]=mp[1][y]\oplus mp[1][y-1]\oplus mp[x][y-1]$$

其中的 $mp[x][y-1]$ 又可以迭上面的式子，即：

$$mp[x][y-1]=mp[x][y-2]\oplus mp[1][y-1]\oplus mp[1][y-2]$$

把这个式子带回原式，得到：

$$mp[x][y]=mp[1][y]\oplus mp[1][y-2]\oplus mp[x][y-2]$$

此时我们已经找到规律，如果我们一直迭代这个式子，我们最终能够得到：

$$mp[x][y]=mp[x][1]\oplus mp[1][y]\oplus mp[1][1]$$

注意我们的前提是 $x$ 为奇数。同理我们可以得到当 $y$ 为奇数时，上式也成立。

现在我们讨论 $x$，$y$ 全都是偶数的情况，我们把

$$mp[x][y]=mp[x-1][y]\oplus mp[x-1][y-1]\oplus mp[x][y-1]\oplus 1$$

按照刚才的推论展开，我们有：

$$
mp[x][y]=mp[1][y]\oplus mp[x-1][1]\oplus mp[1][1]\oplus mp[x-1][1]\oplus mp[1][y-1]\oplus mp[1][1]\oplus mp[x][1]\oplus mp[1][y-1]\oplus mp[1][1]\oplus1
$$

异或全部抵消掉，得到：

$$mp[x][y]=mp[x][1]\oplus mp[1][y]\oplus mp[1][1]\oplus 1$$

上式成立的条件是 $x$，$y$ 全是偶数。


## 做法
通过我们刚才的推论，我们可以把每一个 $mp[x][y]$ 投影成 $mp[1][1]$，$mp[x][1]$ 和 $mp[1][y]$ 之间的关系。其中 $mp[1][1]$ 可以枚举得到。然后我们可以开一个带权并查集，$dep_x$ 表示 $x$ 和根节点的关系。

最后统计答案时，每个连通块都有两种方案，但是由于我们钦定了 $mp[1][1]$，所以 $(1,1)$ 所在连通块只能算一次。

::::info[code]
```cpp
#include<bits/stdc++.h>
#define int long long
#define R(x) x=read()
using namespace std;
inline int read() {
	int x=0,y=1;
	char e=getchar();
	while(e<'0'||e>'9') {
		if(e=='-')y=-1;
		e=getchar();
	}
	while(e>='0'&&e<='9') {
		x=(x<<1)+(x<<3)+(e^'0');
		e=getchar();
	}
	return x*y;
}
const int N=100005,mod=1e9;
int n,m,k;
struct node{
	int x,y,c;
}a[N];
int fa[N<<1],dep[N<<1];
int Find(int x){
	if(x==fa[x])return x;
	int rt=Find(fa[x]);
	dep[x]^=dep[fa[x]];
	return fa[x]=rt;
}
//mp[x][y]=mp[x][1]^mp[1][y]^a11^(x%2==0&&y%2==0)
int work(int a11){
	for(int i=1;i<=n+m;++i)fa[i]=i;
	fa[1]=1+n; 
	memset(dep,0,sizeof dep);
	for(int i=1;i<=k;++i){
		int x=a[i].x,y=a[i].y,c=a[i].c;
		if(x==1&&y==1)continue; 
		int fx=Find(x),fy=Find(y+n);
		bool fl=x%2==0&&y%2==0;
		if(fx==fy&&(dep[x]^dep[y+n]^c^a11^fl))return 0;
		if(fx!=fy){
			fa[fx]=fy;
			dep[fx]=dep[x]^dep[y+n]^c^a11^fl;
		}
	}
	int res=1;
	for(int i=1;i<=n+m;++i){
		if(i==Find(i)&&Find(i)!=Find(1)) res=res*2%mod;
	}
	return res;
}
int mp11[2],ans;
signed main() {
//	freopen("ex.in","r",stdin);
	R(n),R(m),R(k);
	for(int i=1;i<=k;++i){
		R(a[i].x),R(a[i].y),R(a[i].c);
		if(a[i].x==1&&a[i].y==1) mp11[a[i].c]=1;
	}
	for(int i=0;i<2;++i){
		if(!mp11[i])ans+=work(i^1);
	}
	cout<<ans%mod<<"\n";
	return 0;
}
```
::::
