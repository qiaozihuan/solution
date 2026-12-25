从[由乃打扑克](https://www.luogu.com.cn/problem/P5356)来的。

题目要我们求的是关于深度的东西，我们尝试去显式的维护深度。

那么原本的单点修改就变成了子树内所有点深度增加。

则修改和查询都是和子树相关的，我们可以先把这颗树用 dfn 序列拍平。

那么修改就是区间修改了。

考虑如何实现查询。

直接上数据结构维护第 $k$ 小是不现实的，所以我们对第 $k$ 小的数做二分，那我们要实现的问题就是：求有多少个数小于等于一个指定的数 $x$。

你会发现这是一个分块的典型问题，即[教主的魔法](https://www.luogu.com.cn/problem/P2801)。

我们对原序列分块，新开一个数组维护原序列的每一块排序后的值，并给每一块维护一个懒标记。

区间修改的时候，散块直接暴力并重新排序，整块打上懒标记。

区间查询的时候，散块直接暴力查找，整块二分找到对应位置。

取块长为 $\sqrt n$，这样是 $O(n \sqrt n \log n)$ 的。

然后是这题，因为查询带有一个二分，我们需要把块长稍微调大一点，我的写法常数比较小，只需要开到 $900$。

:::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=1e5+5,M=1005;
int dfn[N],dis[N],sz[N],idx;
int ver[N],ne[N],w[N],head[N],tot;
int a[N],b[N],belong[N],tag[M],st[M],ed[M];

inline int read(){
	int s=0,f=1;char ch=getchar();
	while(!isdigit(ch)){if(ch=='-') f=-1;ch=getchar();}
	while(isdigit(ch)) s=(s<<3)+(s<<1)+(ch^48),ch=getchar();
	return s*f;
}

inline void add(int x,int y,int z){
	ver[++tot]=y,w[tot]=z;
	ne[tot]=head[x],head[x]=tot;
}

inline void dfs(int x){
	sz[x]=1,dfn[x]=++idx,a[idx]=dis[x];
	for(int i=head[x];i;i=ne[i]){
		int y=ver[i];dis[y]=dis[x]+w[i];
		dfs(y);sz[x]+=sz[y];
	}
}

inline void change(int x,int y,int k){//区间修改
	if(belong[x]==belong[y]){//散块暴力修改
		for(int i=x;i<=y;i++) a[i]+=k;
		for(int i=st[belong[x]];i<=ed[belong[x]];i++) b[i]=a[i];
		sort(b+st[belong[x]],b+ed[belong[x]]+1);
	}else{//整块暴力做两侧，中间直接打 tag
		for(int i=x;i<=ed[belong[x]];i++) a[i]+=k;
		for(int i=st[belong[x]];i<=ed[belong[x]];i++) b[i]=a[i];
		sort(b+st[belong[x]],b+ed[belong[x]]+1);
		for(int i=st[belong[y]];i<=y;i++) a[i]+=k;
		for(int i=st[belong[y]];i<=ed[belong[y]];i++) b[i]=a[i];
		sort(b+st[belong[y]],b+ed[belong[y]]+1);
		for(int i=belong[x]+1;i<=belong[y]-1;i++) tag[i]+=k;
	}
}

inline int get_min(int x,int y){//求 [x,y] 的最小值
	if(belong[x]==belong[y]){//散块暴力
		int minn=2e9;
		for(int i=x;i<=y;i++) minn=min(minn,a[i]+tag[belong[x]]);
		return minn;
	}else{//整块两边暴力，中间直接查询 b[st[i]]
		int minn=2e9;
		for(int i=x;i<=ed[belong[x]];i++) minn=min(minn,a[i]+tag[belong[x]]);
		for(int i=st[belong[y]];i<=y;i++) minn=min(minn,a[i]+tag[belong[y]]);
		for(int i=belong[x]+1;i<=belong[y]-1;i++) minn=min(minn,b[st[i]]+tag[i]);
		return minn;
	}
}

inline int get_max(int x,int y){//求 [x,y] 的最大值
	if(belong[x]==belong[y]){//散块暴力
		int maxn=-2e9;
		for(int i=x;i<=y;i++) maxn=max(maxn,a[i]+tag[belong[x]]);
		return maxn;
	}else{//整块两边暴力，中间直接查询 b[ed[i]]
		int maxn=-2e9;
		for(int i=x;i<=ed[belong[x]];i++) maxn=max(maxn,a[i]+tag[belong[x]]);
		for(int i=st[belong[y]];i<=y;i++) maxn=max(maxn,a[i]+tag[belong[y]]);
		for(int i=belong[x]+1;i<=belong[y]-1;i++) maxn=max(maxn,b[ed[i]]+tag[i]);
		return maxn;
	}
}

inline int get(int x,int y,int k){//二分求 b 的 [x,y] 中 <=k 的数的数量
	if(b[x]>k) return 0;//特判一个都没有的情况
	int l=x,r=y;
	while(l<r){
		int mid=((l+r+1)>>1);
		if(b[mid]<=k) l=mid;
		else r=mid-1;
	}
	return l-x+1;
}

inline int check(int x,int y,int k){//求序列 [x,y] 中 <=k 的数的数量
	if(belong[x]==belong[y]){//散块直接暴力找
		int ans=0;
		for(int i=x;i<=y;i++)
			if(a[i]+tag[belong[x]]<=k) ans++;
		return ans;
	}else{//散块暴力，整块二分
		int ans=0;
		for(int i=x;i<=ed[belong[x]];i++)
			if(a[i]+tag[belong[x]]<=k) ans++;
		for(int i=st[belong[y]];i<=y;i++)
			if(a[i]+tag[belong[y]]<=k) ans++;
		for(int i=belong[x]+1;i<=belong[y]-1;i++) ans+=get(st[i],ed[i],k-tag[i]);
		return ans;
	}
}

inline int ask(int x,int y,int k){//求区间第 k 小
	int l=get_min(x,y),r=get_max(x,y);
	while(l<r){
		int mid=((l+r)>>1);
		if(check(x,y,mid)>=k) r=mid;
		else l=mid+1;
	}
	return l;
}

signed main(){
	int n,m,len;cin>>n>>m>>len;
	//将树压平成序列
	for(int i=2;i<=n;i++){
		int fa=read(),z=read();
		add(fa,i,z);
	}
	dfs(1);
	//预处理分块，将每一块块内排序
	int block=900,num=n/block;
	for(int i=1;i<=n;i++){
		belong[i]=i/block;ed[belong[i]]=i;
		if(st[belong[i]]==0) st[belong[i]]=i;
	}
	for(int i=0;i<=num;i++){
		for(int j=st[i];j<=ed[i];j++) b[j]=a[j];
		sort(b+st[i],b+ed[i]+1);
	}
	/*
	处理修改和查询
	修改时整块打 tag，散块暴力改并重排
	查询时二分第 k 小的数 tx，然后求有多少个数<=tx
	*/
	while(m--){
		int op=read();
		if(op==1){
			int x=read(),k=read();
			cout<<ask(dfn[x],dfn[x]+sz[x]-1,k)<<"\n";
		}else{
			int x=read(),k=read();
			change(dfn[x],dfn[x]+sz[x]-1,k);
		}
	}
	return 0;
}
```
:::
