哈哈，上周刚因为[一个题](https://vjudge.net/problem/AtCoder-typical90_aw#author=translator:1281311:zh)讲过一个类似的 trick，这周就用上了。

这种翻转的题，我们考虑把它弄成一个异或差分，设 $a_i=A_i\oplus A_{i-1}$，类似地设 $b_i=B_i\oplus B_{i-1}$，那么你发现这个翻转操作 $[l,r]$ 实际上也就是同时翻转 $a_l$ 和 $a_{r+1}$ 的状态。目标是通过这些操作使得 $a_i=b_i$。

由于你一次翻转必须翻转两个点的状态，考虑转成图论求解。我们建出无向边 $(l,r+1)$，那么问题也就转换成：对于每一个点，设 $c_i=a_i\oplus b_i$，选出若干条边使得每个点的度数 $deg_i$ 都与 $c_i$ 的奇偶性一致。

那么实际上这个条件等价于一个联通块里所有的点 $u$ 的 $c_u$ 异或和为 $0$。因为你选了一条边就会改变两个点的 $deg$ 的状态。

好的现在我们来考虑如果禁用了某条边会发生什么。发现如果这条边不是桥就没影响，因为你可以通过联通块内其它的边来补。

然后如果是桥的话，就要考虑一下断开以后两端的联通块是否也满足那个异或和为 $0$ 的条件。使用 tarjan 在找桥的时候顺便用个数组记录一下子树异或和就行了。

然后有一个 corner case 是最开始的 $m$ 条边无论怎么选都不能满足条件，这时候答案都是 $0$。

时间复杂度 $O(n+m)$。

::::info[参考代码]
```
#include<bits/stdc++.h>
using namespace std;
#define pii pair<int,int>
const int N=2e5+10;
int dfn[N],low[N],num=0,sum[N],n,m,a[N],b[N],c[N],ans[N];
string s,t;
vector<pii> g[N];
int flag;//m个都无解 
inline void init(){
	for(int i=1;i<=n+1;i++){
		dfn[i]=low[i]=0;
		sum[i]=0;
		a[i]=b[i]=c[i]=0;
		g[i].clear();
	}
	for(int i=1;i<=m;i++)ans[i]=1;
	num=0;
	flag=1;
}
void tarjan(int x,int fa){
	dfn[x]=low[x]=++num;
	sum[x]=c[x];
	for(auto tmp:g[x]){
		int v=tmp.first,id=tmp.second;
		if(id==fa)continue;
		if(!dfn[v]){
			tarjan(v,id);
			low[x]=min(low[x],low[v]);
			sum[x]^=sum[v];
			if(low[v]>dfn[x]){
				if(sum[v]!=0)ans[id]=0;
			}
		}
		else low[x]=min(low[x],dfn[v]);
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	int T;cin>>T;
	while(T--){
		cin>>n>>m;
		init();
		cin>>s>>t;
		s=" "+s;t=" "+t;
		for(int i=1;i<=n;i++){
			a[i]=(s[i]-'0')^(s[i-1]-'0');
			b[i]=(t[i]-'0')^(t[i-1]-'0');
			c[i]=a[i]^b[i];
		}
		for(int i=1;i<=n;i++)c[n+1]^=c[i];
		for(int i=1,l,r;i<=m;i++){
			cin>>l>>r;
			g[l].push_back({r+1,i});
			g[r+1].push_back({l,i});
		}
		for(int i=1;i<=n+1;i++){
			if(!dfn[i]){
				tarjan(i,0);
				if(sum[i]!=0)flag=0;
			}
		}
		if(!flag){
			for(int i=1;i<=m;i++)ans[i]=0;
		}
		for(int i=1;i<=m;i++)cout<<ans[i];
		cout<<"\n";
	}
	return 0;
}
/*6
4 4
0000
0101
1 1
2 2
3 3
4 4
5 5
00000
11111
1 5
1 4
2 5
1 1
5 5
6 6
000000
111110
1 1
2 2
3 3
4 4
1 4
5 5
6 3
000000
000001
1 1
3 3
5 5
7 7
0000000
1111100
1 1
2 2
1 2
3 3
4 4
3 5
5 5
2 3
00
11
1 2
1 1
2 2*/
```

::::

这种题说实话第一次见的话要想到转成图论还是有点难度的吧。
