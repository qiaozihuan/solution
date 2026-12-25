提供一个非常简洁，不需要太多思考的做法，和官方做法不同。

容易发现问题就是每次我们可以给 $31$ 个 $3\times 3$ 方格染色，然后所有“和未染色方格相邻”的方格会清空染色。

正常思考，从上往下一行行填，假设已经填满了若干行，此时发现（除了最后快填满的时候）至少给 $m$ 个染色的格子清空。$m=273$，但是我们一次最多填 $279$ 个，因为要通过本题需要平均一次至少多染色三个，也就是顶多浪费 $3$ 个，限制非常紧。

直接让每列被染色的时刻为一个前缀，令其高度为 $h_i$。

考虑怎么样会浪费，两种可能：

- 填 $3\times 3$ 时填到了已经染色的格子。
- 进入下一轮时 $|h_i-h_{i-1}|>1$，此时会让较高的列被进一步削平。

一时找不到什么通用的最优化方案，那干脆直接贪心。每次找到 $h_i$ 最左侧的最小值，钦定必须在上面搭 $3$ 格。此时中心只剩三种选择，因为其列坐标必须为 $[i-1,i+1]$。

枚举三种方案，令其收益为：新覆盖格子数量，加上两侧原本高度差，减去两侧新高度差。测了一发直接过了。具体实现看代码。

实测需要 $t=24772<24843$ 的限制，比官 sol 的普通版本稍劣一点，直接使用 $O(mtk)$ 的时间复杂度暴力实现即可通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,h[275],nh[275];
struct node{int x,y;};
vector<vector<node>> ans;
int main(){
	cin>>n>>m,h[0]=h[m+1]=nh[0]=nh[m+1]=n;
	for(int i=1;i<=m;i++) h[i]=0;
	int cnt=0;
	while(1){
		for(int i=1;i<=m;i++) nh[i]=max(0,min({h[i]==n?h[i]:h[i]-1,h[i-1],h[i+1]})); swap(h,nh);
		vector<node> cur;
		for(int _=1;_<=31;_++){
			int mp=0,mn=n+1;
			for(int i=1;i<=m;i++)if(h[i]<mn) mp=i,mn=h[i];
			int v=min(n,mn+3),mx=-1,x;
			for(int j=max(1,mp-1);j<=min(m,mp+1);j++){
				int cur=max(0,v-h[j])+max(0,v-h[j-1])+max(0,v-h[j+1]);
				if(j-2>=1) cur+=abs(h[j-1]-h[j-2])-abs(h[j-2]-v);
				if(j+2<=m) cur+=abs(h[j+2]-h[j+1])-abs(h[j+2]-v);
				if(cur>mx) mx=cur,x=j; 
			}
			cur.push_back({min(n,mn+2),x});
			h[x]=max(h[x],v),h[x-1]=max(h[x-1],v),h[x+1]=max(h[x+1],v);
		}
		ans.push_back(cur);
		bool flg=1;
		for(int i=1;i<=m;i++)if(h[i]<n) flg=0;
		if(flg) break;
	}
	cout<<ans.size()<<" "<<31<<'\n';
	for(vector<node> &v:ans)for(node &t:v) cout<<t.x<<" "<<t.y<<'\n';
	return 0;
}
```
