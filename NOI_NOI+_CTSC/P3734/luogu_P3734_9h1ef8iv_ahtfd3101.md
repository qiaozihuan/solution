### 没有障碍的情况：
由于每一步都可以任选若干步转移，所以只要 $\operatorname{popcount(x)},\operatorname{popcount(y)},\operatorname{popcount(z)}$ 均相等，两个点就是等价的（方案数相同）。因此答案仅与 $n,m,r$ 的 $\operatorname{popcount}$ 有关。\
以下令 $(i,j,k)$ 表示满足 $(\operatorname{popcount(x)},\operatorname{popcount(y)},\operatorname{popcount(z)})=(i,j,k)$ 的点。\
显然我们不应该走到不满足 $x\subseteq n$ 或 $y\subseteq m$ 或 $z\subseteq r$ 的点，可以默认 $n,m,r$ 中为 $0$  的二进制位不存在。\
存在一个 DP：$f_{i,j,k}$ 表示从 $(0,0,0)$ 到 $(i,j,k)$ 的方案数。\
转移可以从每一位走，有 $f_{i,j,k}=\sum\limits_{x=0}^{i-1}f_{x,j,k}\times\binom{i}{x}+ \sum\limits_{y=0}^{j-1}f_{i,y,k}\times\binom{j}{y}+ \sum\limits_{z=0}^{k-1}f_{i,j,z}\times\binom{k}{z}$。
### 障碍互不可达的情况：
容斥，答案为总方案数减去经过其中某个点的方案数。\
注意 $f_{i,j,k}$ 也可以走若干步使得三个维度的 $\operatorname{popcount}$ 分别增加了 $i,j,k$ 的方案数。\
因此经过障碍 $(x,y,z)$ 的方案数就是 $f_{x,y,z}\times f_{n-x,m-y,r-z}$。
### 正解：
此时记录 $g_i$ 表示走到第 $i$ 个障碍的方案数，对于所有被这个障碍偏序（在三个维度上被包含）的位置，都可以走到此障碍产生贡献。\
设障碍 $i$ 位于 $(x,y,z)$，障碍 $j$ 位于 $(x',y',z')$，于是有一个转移：$g_i=f_{x,y,z}-\sum\limits_{x\ge x'\operatorname{and}y\ge y'\operatorname{and}z\ge z'} g_j\times f_{x-x',y-y',z-z'}$（此时 $j$ 及以前的所有障碍都未经过，$j$ 被经过，因此不会重复计算）。\
将障碍排序即可实现转移。\
时间复杂度 $O(\operatorname{log}^3n+o^2)$，能过。
### Code：
```cpp
#include <bits/stdc++.h>
#define ll long long
#define pb emplace_back
#define R read()
#define out(x,y) ((y|x)!=x)
using namespace std;
inline ll read(){
	ll x=0;char c=getchar();
	while(c<'0'||c>'9') c=getchar();
	while(c>='0'&&c<='9') x=x*10+c-'0',c=getchar();
	return x;
}
const ll INF=0x3f3f3f3f,N=70,K=10005,M=998244353;
struct point{
	ll x,y,z;
	int cx,cy,cz;
	friend bool operator== (point a,point b){
		return a.x==b.x&&a.y==b.y&&a.z==b.z;
	}
	friend bool operator< (point a,point b){
		if(a.x!=b.x) return a.x<b.x;
		if(a.y!=b.y) return a.y<b.y;
		return a.z<b.z;
	}
}p[K];
ll sx,sy,sz,k,cnt=1,qx,qy,qz;
ll f[N][N][N],g[K],fc[N],iv[N];
int count(ll x){
	int res=0;
	while(x) res++,x^=x&-x;
	return res;
}
ll C(int x,int y){ return fc[x]*iv[y]%M*iv[x-y]%M; }
ll power(ll x,int y){
	ll res=1;
	while(y){
		if(y&1) res*=x,res%=M;
		x*=x,x%=M,y>>=1;
	}
	return res;
}
int main(){
	p[1]={sx=R,sy=R,sz=R},k=R,fc[0]=1;
	for(int i=1;i<N;i++) fc[i]=fc[i-1]*i%M;
	iv[N-1]=power(fc[N-1],M-2);
	for(int i=N-2;~i;i--) iv[i]=iv[i+1]*(i+1)%M;
	f[0][0][0]=1;
	for(int i=0;i<N;i++){
		for(int j=0;j<N;j++){
			for(int k=0;k<N;k++){
				if(!(i|j|k)) continue;
				ll ss=0;
				for(int x=0;x<i;x++)
					ss+=f[x][j][k]*C(i,x),ss%=M;
				for(int y=0;y<j;y++)
					ss+=f[i][y][k]*C(j,y),ss%=M;
				for(int z=0;z<k;z++)
					ss+=f[i][j][z]*C(k,z),ss%=M;
				f[i][j][k]=ss;
			}
		}
	}
	for(int i=1;i<=k;i++){
		qx=R,qy=R,qz=R;
		if(out(sx,qx)||out(sy,qy)||out(sz,qz)) continue;
		p[++cnt]={qx,qy,qz};
	}
	sort(p+1,p+cnt+1);
	for(int i=1;i<=cnt;i++){
		p[i].cx=count(p[i].x);
		p[i].cy=count(p[i].y);
		p[i].cz=count(p[i].z);
	}
	for(int i=1;i<=cnt;i++){
		g[i]=f[p[i].cx][p[i].cy][p[i].cz];
		for(int j=1;j<i;j++){
			if(out(p[i].x,p[j].x)||out(p[i].y,p[j].y)||out(p[i].z,p[j].z)) continue;
			g[i]+=M-g[j]*f[p[i].cx-p[j].cx][p[i].cy-p[j].cy][p[i].cz-p[j].cz]%M;
		}
		g[i]%=M;
	}
	printf("%lld\n",g[cnt]);
	return 0;
}
```
