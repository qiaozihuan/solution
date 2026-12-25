* 看到此题题解只有一篇较为完整却会被卡的，所以写了此篇题解。

* 因为原题数据坏了，就自己造了些数据 [U178862](https://www.luogu.com.cn/problem/U178862)


------------

## 前置芝士

普通的状压DP ~~不会的出门右转百度~~

插头DP（其实就是一点思想） [模板](https://www.luogu.com.cn/problem/P5056) [awa](https://www.luogu.com.cn/blog/wyd20230071/solution-p1713)

------------

## Solution

看到数据范围 $1\le n\le 150$，$1\le m\le10$ ，很容易想到状态压缩。（因为 $m\le10$ ）

然后考虑如何状压:


* 我们在这里将一行压缩为一个数，DP 时一行一行处理。

1. 对于一个状态，我们可以什么都不做，转移到下一行。

2. 对于一个状态，我们可以以此行的某个空白的点为左上角，贴上 $2 \times 3$ 或 $3 \times 2$ 的海豹（当然要先判断不会贴到窟窿上），然后加入此行状态。（因为每行可能贴不止一张海豹）

然后考虑如何实现：

* 我们用每一位上的数表示从当前位置开始（向下）有几个格子被现有海豹占据。

* 每换一行将所有的数值减 $1$ 。

* 对于一张海豹，有 $2 \times 3$ 和 $3 \times 2$ 两种规格，那么对于一个点，有 $3,2,1,0$ 四种数值。（对于一个空白点（数值为 $0$），若贴上 $3 \times 2$ 的海豹则标记为 $3$，意为从这个点开始有 $3$ 格被海豹占据，$2 \times 3$ 同理）。

* 于是用 $4$ 进制表示，最大不超过 $4^{10}$，即 $2^{20}$。


然后算一下复杂度，$O(2^{20} \times 150 \times 10)$，$15$ 亿，还有一些常数没算，肯定超时。

随即我们可以发现 $2^{20}$ 个状态中有很多没用上。（比如在 $m=5$ 时 $1,2,0,0,0$ 就不可能出现）。


于是开始优化:

学过 插头DP 的人应该知道，插头DP 里无用的状态有很多，于是就用一个哈希去重，将剩下的存入一个列表中。

我们也学 插头DP，发现其实有用的状态不超过 $5500$ 个。![](//啧.tk//jk)


这复杂度一下就下来了。

有一个要特别注意的是 DP 的顺序要从小到大，否则 ~~你会WA#7~~ 你转移的状态不是最优，我的解决办法是把每个转移过元素都移除，这样就算第一次不是最优第二次还会再更新，还有一种理论可行的方法（我没试过，太麻烦）是把所有元素放到一个小根堆里。（因为只能贴海豹，所以数值只能变大）

然后就是些细节。

#### $code:$ 

因为本人太菜码的太烂，所以写的代码要开氧。（开不开氧天差地别）


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int inline maxx(int x,int y){
	return x>y? x:y;
}
struct DP{
	int zy[5500];
	int gs[5500];
	int top;
	map<int,int>mp;
	void inline clear(){
		top=0;
		mp.clear();
	}
	void inline add(int x,int y){
		int k=mp[x];
		if(!k){
			mp[x]=++top;
			k=top;
			zy[k]=x;
			gs[k]=y;
		}
		else{
			gs[k]=maxx(gs[k],y);
		}
	}
}dp[2];
int n,m;
int dt[155][12];
int inline cl(int k){
	int zan[12],ztop=0;
	while(k){
		zan[++ztop]=k%4;
		if(zan[ztop])zan[ztop]--;
		k>>=2;
	}
	while(ztop){
		k+=zan[ztop--];
		k<<=2;
	}
	k>>=2;
	return k;
}
bool inline pd(int l,int r,int ll,int rr){
	if(ll>n||rr>m)return 1;
	for(int i=l;i<=ll;i++){
		for(int j=r;j<=rr;j++){
			if(dt[i][j])return 1;
		}
	}
	return 0;
}
void ask32(int zy,int k,int x,int y){
	if(y>m-1)return ;
	k++;
	int zan[16];
	for(int i=1,zzy=zy;i<=m;i++){
		zan[i]=zzy%4;
		zzy>>=2;
	}
	if(zan[y]||zan[y+1])return ;
	if(pd(x,y,x+2,y+1))return ;
	zan[y]=zan[y+1]=3;
	zy=0;
	for(int i=m;i>0;i--){
		zy+=zan[i];
		if(i>1)zy<<=2;
	}
	dp[0].add(zy,k);
}
void ask23(int zy,int k,int x,int y){
	if(y>m-2)return ;
	k++;
	int zan[16];
	for(int i=1,zzy=zy;i<=m;i++){
		zan[i]=zzy%4;
		zzy>>=2;
	}
	if(zan[y]||zan[y+1]||zan[y+2])return ;
	if(pd(x,y,x+1,y+2))return ;
	zan[y]=zan[y+1]=zan[y+2]=2;
	zy=0;
	for(int i=m;i>0;i--){
		zy+=zan[i];
		if(i>1)zy<<=2;
	}
	dp[0].add(zy,k);
}
void js(int x){
	for(int i=1;i<=dp[0].top;i++){
		int zy=dp[0].zy[i],k=dp[0].gs[i];
		dp[0].mp[zy]=0;
		dp[1].add(cl(zy),k);
		for(register int i=1;i<m;i++){
			ask32(zy,k,x,i);
			ask23(zy,k,x,i);
		}
	}
}
signed main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			scanf("%lld",&dt[i][j]);
		}
	}
	dp[0].clear();
	dp[1].clear();
	dp[0].add(0,0);
	for(int i=1;i<=n;i++){
		js(i);
		dp[0]=dp[1];
		if(i!=n)dp[1].clear();
	}
	int zz=dp[1].mp[0];
	cout<<dp[1].gs[zz]<<endl;
}
```
