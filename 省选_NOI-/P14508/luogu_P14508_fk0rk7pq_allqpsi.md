考场上成功推错时间复杂度，导致没想一个明显的优化，少了 $44$ 分，优势在我。

先考虑有无解。由裴蜀定理可得，我们只可以确定答案在哪个大小为 $ai$ 数组每个数的 $\gcd$ 的区间。所以要确定答案 $ai$ 数组每个数的 $\gcd$ 必须为 $1$，否则无解。

现在我们来考虑求解。假设当前我们**刚刚**得知答案在 $[a,b]$ 内，我们现在便一定在点 $a$ 或点 $a+b$。我们便设 $f_{i,j,k}$ 表示 $a=i,b=j$ 并且我们当前在点 $a$ 还是点 $a+b$。我们便可以往区间 $[a,b]$ 里面走来转移。

假设 $ff_{c,d}$ 表示从 $c$ 走到 $d$ 的代价。当我们走到 $x$ 答案一定在 $[a,x-1]$ 或 $[x,b]$ 里面。因为是考虑最坏情况，所以我们的转移方程便为 $f_{i,j,0}=\max(f_{i,x-1,1},f_{x,j,0})+ff_{i,x}$。当 $k=1$ 的转移式就不推了。

考虑优化。我们发现因为棋盘有无数格我们并不在乎 $i$ 和 $j$ 到底是什么，只在乎区间的大小。而移动也一样，我们只需要 $c$ 和 $d$ 的距离。这时我们便可以减少一层循环。我们将 $ff$ 改为 $ff_c$ 表示向 $[a,b]$ 内走 $c$ 步的最小代价。再设一个 $f3_d$ 数组表示走 $d$ 步最小的代价。我们枚举 $j$ 便可以得到 $ff_c= \min (ff_c,f3[ai_j-i]+bi_j)$。而 $f$ 可以通过 $f_{i,0}= \min (f_{i,0}, \max (f_{c,1},f_{i-c,0})+ff_c)$ 转移。

用最短路来预处理 $f3$，暴力预处理 $ff$，我们便做完了。

#### 代码：

```
#include<bits/stdc++.h>
#define int long long
#define double long double
#define set(ai,k) memset(ai,k,sizeof(ai))
#define rep(i,s,t) for(int i=s;i<=t;i++)
#define frep(i,s,t) for(int i=s;i>=t;i--)
#define rep1(i,s,t) for(int i=s;i<t;i++)
#define frep1(i,s,t) for(int i=s;i>t;i--)
#define srt(ai,n) sort(ai+1,ai+n+1)
#define csrt(ai,n,cmp) sort(ai+1,ai+n+1,cmp)
#define pb push_back
#define ppb pop_back
//#define ls (rt<<1)
#define rs ((rt<<1)|1)
#define pint pair<int,int>
#define fst first
#define scd second
#define mp make_pair
#define ins insert
#define min(a,b) ((a<b)?(a):(b))
#define max(a,b) ((a>b)?(a):(b))
using namespace std;
const int N=1e5+5,M=2005,mod=1e9+7,inf=1e16;
int c,t,f[N][2],ff[N],f3[N],f4[N],n,m,ai[N],bi[N],ab,mx;
bool vis[N];
inline int read(){
	int x=0;
	short f=1;
	char c=getchar();
	while(c>57||c<48){
		if(c==45) f=-1;
		else f=1;
		c=getchar();
	}
	while(c<58&&c>47){
		x=(x<<1)+(x<<3)+(c^48);
		c=getchar();
	}
	return x*f;
}
inline void write(int x){
	if(x<0ll) putchar(45),x=~x+1;
	if(x>9ll) write(x/10);
	putchar(x%10|48);
}
struct node{
	int x,y;
	bool operator<(node l)const{
		return y>l.y;
	}
}x;
priority_queue<node>qi;
int gcd(int a,int b){
	if(a%b==0)return b;
	return gcd(b,a%b);
}
signed main(){
//	freopen("a.in","r",stdin);
//	freopen("a.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie();cout.tie();
	c=read();t=read();
	while(t--){
		n=read();m=read();mx=-1e9;
		rep(i,0,n*2)f[i][0]=f[i][1]=ff[i]=f3[i]=inf,vis[i]=0;
		rep(i,1,m)ai[i]=read(),mx=max(mx,ai[i]);
		ab=ai[1];
		rep(i,2,m)ab=gcd(ab,ai[i]);
		rep(i,1,m)bi[i]=read();
		if(ab!=1){cout<<-1<<endl;continue;}
		f3[0]=0;
		qi.push(node{0,0});
		while(!qi.empty()){
			x=qi.top();
			qi.pop();
			if(vis[x.x])continue;
			vis[x.x]=1;
			rep(i,1,m){
				if(x.x+ai[i]<=2*mx&&f3[x.x+ai[i]]>x.y+bi[i])f3[x.x+ai[i]]=x.y+bi[i],qi.push(node{x.x+ai[i],f3[x.x+ai[i]]});
				if(x.x-ai[i]>=0&&f3[x.x-ai[i]]>x.y+bi[i])f3[x.x-ai[i]]=x.y+bi[i],qi.push(node{x.x-ai[i],f3[x.x-ai[i]]});
			}
		}
	//	rep(i,1,3*n)cout<<f3[i]<<' ';
		rep(i,1,n)rep(j,1,m)if(ai[j]>=i)ff[i]=min(ff[i],f3[ai[j]-i]+bi[j]);
		f[1][0]=f[1][1]=0;
		rep(i,2,n){
			rep1(j,1,min(mx+1,i))f[i][0]=min(f[i][0],max(f[j][1],f[i-j][0])+ff[j]);
			rep(j,max(1,i-mx-1),i-1)f[i][1]=min(f[i][1],max(f[j][0],f[i-j][1])+ff[j]);
			f[i][0]=min(f[i][0],f[i][1]+ff[i]);
			f[i][1]=min(f[i][1],f[i][0]+ff[i]);
		}cout<<f[n][0]<<endl;
	}
}

```

NOIP 一等线上，我们不见不散！
