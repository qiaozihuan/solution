分治做法。

首先我们都知道求绝对众数可以摩尔投票，且摩尔投票满足交换律、结合律。

对于矩阵加 $[xl,xr],[yl,yr]$，我们考虑猫树分治，我们设 $solve(l,r)$ 表示处理所有 $[xl,xr]$ 被 $[l,r]$ 包含的矩阵加操作。

考虑先处理 $[xl,xr]$ 跨过 $mid$ 的操作，然后分成 $[xl,xr]$ 在 $mid$ 左边和 $[xl,xr]$ 在 $mid$ 右边，分别递归处理。

如何处理 $[xl,xr]$ 跨过 $mid$ 的操作？由于已经跨过了 $mid$，于是我们做一次前缀和，一次后缀和即可。

最后拿二维树状数组判一下是否是绝对众数就做完了。

时间复杂度是 $O((n^2+q)\log^2n)$。


```cpp
#include<bits/stdc++.h>
#define ll long long
#define fir first
#define sec second
using namespace std;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
const int Maxn=1005,N=5e5+5;
int n,q;
struct Node{
	ll c,k;
	inline Node operator+(const Node&b)const{
		if(c==b.c)return (Node){c,k+b.k};
		return k>b.k?(Node){c,k-b.k}:(Node){b.c,b.k-k};
	}
}ans[1005][1005],pre[1005][1005],suf[1005][1005];
struct node{
	int xl,yl,xr,yr;Node data;
};
vector<node>g[N];
vector<pair<short,short> >f[1000006];
ll sum[1005][1005];
ll t[1005][1005];
inline void add(int x,int y,ll p){
	if(!x||!y)return;
	for(int i=x;i<=n;i+=i&-i)
		for(int j=y;j<=n;j+=j&-j)t[i][j]+=p;
}
inline ll query(int x,int y){
	ll res=0;
	for(int i=x;i;i-=i&-i)
		for(int j=y;j;j-=j&-j)res+=t[i][j];
	return res;
}
void solve(int l,int r,vector<node>a){
	if(a.empty())return;
	if(l==r){
		for(node i:a)
			for(int j=i.yl;j<=i.yr;j++)
				ans[l][j]=ans[l][j]+i.data;
		return;
	}int mid=l+r>>1;
	for(int i=l-1;i<=mid;i++)for(int j=1;j<=n;j++)pre[i][j]={0,0};
	for(int i=mid+1;i<=r+1;i++)for(int j=1;j<=n;j++)suf[i][j]={0,0};
	vector<node>b,c;
	for(node i:a){
		if(i.xr<=mid)b.push_back(i);
		else if(i.xl>mid)c.push_back(i);
		else{
			for(int j=i.yl;j<=i.yr;j++)pre[i.xl][j]=pre[i.xl][j]+i.data;
			for(int j=i.yl;j<=i.yr;j++)suf[i.xr][j]=suf[i.xr][j]+i.data;
		}
	}
	for(int i=l;i<=mid;i++){
		for(int j=1;j<=n;j++)pre[i][j]=pre[i][j]+pre[i-1][j],ans[i][j]=ans[i][j]+pre[i][j];
	}
	for(int i=r;i>mid;i--){
		for(int j=1;j<=n;j++)suf[i][j]=suf[i][j]+suf[i+1][j],ans[i][j]=ans[i][j]+suf[i][j];
	}
	solve(l,mid,b);solve(mid+1,r,c);
}
signed main(){
//	freopen(".in","r",stdin);
//	freopen("1.out","w",stdout);
	n=read();q=read();
	vector<node>tmp;
	for(int i=1;i<=q;i++){
		int x0=read(),y0=read(),x=read(),y=read(),c=read(),k=read();
		tmp.push_back((node){x0,y0,x,y,(Node){c,k}});
		sum[x0][y0]+=k;sum[x0][y+1]-=k;sum[x+1][y0]-=k;sum[x+1][y+1]+=k;
		g[c].push_back((node){x0,y0,x,y,(Node){c,k}});
	}
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++)sum[i][j]+=sum[i-1][j]+sum[i][j-1]-sum[i-1][j-1];
	solve(1,n,tmp);
	for(int i=1;i<=n;i++)for(int j=1;j<=n;j++){
		if(ans[i][j].c)f[ans[i][j].c].push_back(make_pair(i,j));
		else ans[i][j].c=-1;
	}
	for(int i=1;i<=q;i++){
		for(node j:g[i]){add(j.xl,j.yl,j.data.k);add(j.xr+1,j.yl,-j.data.k);add(j.xl,j.yr+1,-j.data.k);add(j.xr+1,j.yr+1,j.data.k);}
		for(pair<short,short>j:f[i]){
			int x=j.fir,y=j.sec;
			if(query(x,y)*2<=sum[x][y])ans[x][y].c=-1;
		}
		for(node j:g[i]){add(j.xl,j.yl,-j.data.k);add(j.xr+1,j.yl,j.data.k);add(j.xl,j.yr+1,j.data.k);add(j.xr+1,j.yr+1,-j.data.k);}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++)printf("%d ",ans[i][j].c);
		puts("");
	}
	return 0;
}

```
