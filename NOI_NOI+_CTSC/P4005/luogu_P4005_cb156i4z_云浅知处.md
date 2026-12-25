地铁线路一共有以下八种情况：（借用<https://www.luogu.com.cn/article/xlzuqwsb>的图）

![](https://cdn.luogu.com.cn/upload/image_hosting/bvryawpp.png)

我们需要最小化所有曲线之间两两的交点个数之和。这里两个曲线之间的交点个数其实不一定是定值，比如我们可以故意扭一下多出来两个交点（如下图），但这种过去的情况显然不优，而且改成正常走也不会更差，因此所有的曲线之间两两的交点个数都能同时取到最小值。

![](https://cdn.luogu.com.cn/upload/image_hosting/kyhyns0r.png)

首先可以发现 2 一定不如 1：对于所有的形状以及区间的排列方式，与 $1$ 的交点数一定不超过与 $2$ 的交点数。注意不一定相等，通过枚举得到，唯一的反例形如：

![](https://cdn.luogu.com.cn/upload/image_hosting/txe4vesg.png)

> 图中绿线只和红线相交，不和蓝线相交。但不存在只和蓝线相交，不和红线相交的曲线。

因此，存在一种最优方案不使用 2 号曲线；同理也存在最优解不用 5 号曲线。

接下来再考虑 3,4 两种曲线，我们证明：对于一个同时存在 3,4 两种曲线的方案，我们同时把所有 4 换成 3，此时方案一定不会变差。这里，我们并不能说「对任意的区间端点排列顺序以及另一种曲线 $x$，两个端点 $i,j$ 用 3,4 曲线连接时和曲线 $x$ 的交点数相同」，反例如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/9u6hx082.png)

> 图中的绿线分别只和蓝线、红线相交。不过通过枚举发现，这是唯二的两边交点数不同的情况。

对于第一种情况，由于我们是同时把 4 换成 3，因子绿线也会跟着换过去，交点数仍然是 $0$；对于第二种情况，把图中红线换成蓝线后交点数从 $2$ 减小至 $0$。因此把所有 4 换成 3 一定不劣。同理，7 换成 8 也一定不劣。

综上我们证明了存在一种最优解只使用以下四种曲线：（图源<https://www.luogu.com.cn/article/5bg3cfct>）

![](https://cdn.luogu.com.cn/upload/image_hosting/u2ailzvq.png)

现在直接枚举可以得到 $O(n4^{n/2})$ 做法，考虑优化。我们把所有点对按照左端点排序，可以发现如果钦定 $l_i<l_j$，那么 $i$ 和别的曲线的交点可以看成在 $r_i$ 位置的一个向上或向下无限延伸的射线和其他曲线的交点，如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/xpluysed.png)

> 图中并没有画全所有情况，但可以发现所有情况都是满足条件的。

同理剩下的状态也可以等效为这样的一条向上或向下的竖线。于是本质不同的状态就只有 $O(2^{n/2})$ 种，我们从前往后搜索，同时用数据结构优化求交点个数，时间复杂度就是 $O(2^{n/2}\log n)$，可以通过。

下面的实现的是 $O(n2^{n/2})$ 的代码。

```cpp
#include<bits/stdc++.h>

#define ll long long
#define mk make_pair
#define fi first
#define se second

using namespace std;

inline int read(){
	int x=0,f=1;char c=getchar();
	for(;(c<'0'||c>'9');c=getchar()){if(c=='-')f=-1;}
	for(;(c>='0'&&c<='9');c=getchar())x=x*10+(c&15);
	return x*f;
}

template<typename T>void cmax(T &x,T v){x=max(x,v);}
template<typename T>void cmin(T &x,T v){x=min(x,v);}

const int N=55;
int n,a[N],L[N],R[N];
vector<int>cols;

int chk_sc(int l,int r,int x,int s,int t,int y){
	if(x>y)swap(x,y),swap(l,s),swap(r,t);
	if(x==0&&y==0)return (l<=s&&r>=s&&r<=t)||(s<=l&&l<=t&&r>=t);
	if(x==0&&y==1)return 0;
	if(x==0&&y==2)return l<=t&&t<=r;
	if(x==0&&y==3)return l<=s&&s<=r;
	if(x==1&&y==1)return (l<=s&&r>=s&&r<=t)||(s<=l&&l<=t&&r>=t);
	if(x==1&&y==2)return l<=s&&s<=r;
	if(x==1&&y==3)return l<=t&&t<=r;
	if(x==2&&y==2)return (l<=s)==(t<=r);
	if(x==2&&y==3)return 1-(r<=s||t<=l);
	if(x==3&&y==3)return (l<=s)==(t<=r);
	return -1;
}

int now=0,ans=1e9,tp[N];
void dfs(int nw){
	if(now>=ans)return ;
	if(nw==cols.size())return cmin(ans,now);
	int i=cols[nw];
	vector<int>cnt(4);
	for(int _=0;_<nw;_++){
		int j=cols[_];
		for(int c=0;c<=3;c++)cnt[c]+=chk_sc(L[i],R[i],c,L[j],R[j],tp[j]);
	}
	
	if(cnt[0]<cnt[2])tp[i]=0,now+=cnt[0],dfs(nw+1),tp[i]=-1,now-=cnt[0];
	else tp[i]=2,now+=cnt[2],dfs(nw+1),tp[i]=-1,now-=cnt[2];
	if(cnt[1]<cnt[3])tp[i]=1,now+=cnt[1],dfs(nw+1),tp[i]=-1,now-=cnt[1];
	else tp[i]=3,now+=cnt[3],dfs(nw+1),tp[i]=-1,now-=cnt[3];
}

void solve(){
	n=read();
	for(int i=1;i<=n;i++){
		a[i]=read();
		if(!L[a[i]])L[a[i]]=i;
		else R[a[i]]=i,cols.emplace_back(a[i]);
	}

	sort(cols.begin(),cols.end(),[&](int i,int j){return L[i]<L[j];});

	ans=1e9,dfs(0);
	cout<<ans<<endl;

	vector<int>().swap(cols);
	for(int i=1;i<=n;i++)L[i]=R[i]=0;
}

signed main(void){

	int tt=read();while(tt--)solve();

	return 0;
}
```
