好像题解里很多就是整体二分耶。QWQ

~~整体二分是什么，能吃吗？~~

## 前言

由于本蒟蒻不会整体二分，所以这里是一篇主席树的题解。

## 正文

这里运用到了一个做题时的经典套路：**转化题意**。就是平时做线段树、主席树的题，都是先在线段树中放东西，然后查询时直接进入树里乱搞。其实我们可以把本来要查询的放到线段树中再将本来放在线段树中的东西进行查询，再将答案放入本来要查询的数组里。（大概就是这个意思）QWQ

那这道题，我们就可以将题意转化成一个木板被所有子弹打，打到第几个子弹时木板会碎。

恭喜你，这样这道题就已经做出一半了。

之后要想的是，如何将刚才转化后的题意用一种优秀的算法实现。

这里我要说的是，即使你是为了练习主席树而做的这道题，不要直接带入主席树，而是先将它具体化，去探索它的解法，当发现它需要求一个静态区间第 $k$ 小，再去想主席树如何实现。~~不要像我一样，想都不想直接往主席树那里乱搞，突然发现好像主席树没法做而去借鉴题解。QWQ~~

形象化，可以说是对于第 $i$ 个木板，答案要加在区间 $[l_i,r_i]$ 的中时间第 $s_i$ 个子弹上（时间就是第几个出现的时间就是几）。如果直接用主席树板子的话肯定不行（~~我就是直接用的板子~~），所以要有一个桶，存第 $i$ 个位置的子弹的时间，由于可能有多个子弹在同一位置发射，所以要用 `vector` 存。还有就是可能有的地方没有子弹发射，这个地方要存一个比所有时间更大的值（比如说 $m+1$）。

这样就可以用主席树维护了。

## 代码

```cpp
#include<bits/stdc++.h>
#define XD 114514
#define MAXN 200010
using namespace std;
int n,m;
vector<int> a[MAXN];
struct QWQ{
	int l,r,s;
} q[MAXN];
int ans[MAXN];
struct tree{
	int l,r,val;
} t[MAXN*80];
int top[MAXN],cnt;
int modify(int x,int l,int r,int k){//和主席树板子没有区别
	int nem=++cnt;t[nem]=t[x];t[nem].val++;
	if(l==r) return nem;
	int mid=l+r>>1;
	if(k<=mid) t[nem].l=modify(t[x].l,l,mid,k);
	else t[nem].r=modify(t[x].r,mid+1,r,k);
	return nem;
}
int query(int x,int y,int l,int r,int k){
	int nem=t[t[y].l].val-t[t[x].l].val;
	if(l==r) return l;
	int mid=l+r>>1;
	if(k<=nem) return query(t[x].l,t[y].l,l,mid,k);
	else return query(t[x].r,t[y].r,mid+1,r,k-nem); 
}
int main(){
	ios::sync_with_stdio(false);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>q[i].l>>q[i].r>>q[i].s;
	}
	for(int i=1;i<=m;i++){
		int x;cin>>x;
		a[x].push_back(i);
	}// 下面的 2e5 是位置最大值
	for(int i=1;i<=2e5;i++) if(!a[i].size()) a[i].push_back(m+1);
	for(int i=1;i<=2e5;i++){
		top[i]=top[i-1];
		for(int j=0;j<a[i].size();j++){
			top[i]=modify(top[i],1,m+1,a[i][j]);
		}
	}
	for(int i=1;i<=n;i++){
		int nem=query(top[q[i].l-1],top[q[i].r],1,m+1,q[i].s);
		if(nem==m+1) continue;//m+1 
		ans[nem]++;
	}
	for(int i=1;i<=m;i++) cout<<ans[i]<<"\n";
	return 0;
}

```
