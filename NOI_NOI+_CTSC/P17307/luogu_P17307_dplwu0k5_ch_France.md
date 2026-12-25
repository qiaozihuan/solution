[点击此处食用更佳。](https://www.luogu.com.cn/article/dplwu0k5)

## 一些发现：

过掉这个题目之后才发现有一篇题解的思路和我的几乎是一样的耶！膜拜 dalao！

## 思路：

这个题目中可能有段话不是很好理解：“她可以通过一次跳跃移动到任意一个满足 $\text{dist}(x,y) \le k$ 的节点 $y$ 上。”我们把这句话转换一下：最多连续移动 $k$ 条边，移动过程中若未耗尽步数则不计落地代价，仅在步数耗尽时必须记录当前节点的颜色代价。

设计状态 $step$ 表示当前还剩多少步可以走，$black$ 表示踩到黑色格子的次数。用 BFS 预处理出 $dis_u$。表示节点 $u$ 到最近的白点的最短距离。白点不增加代价，而且能够将 $step$ 刷新为 $k$，因此我们在路径中先考虑如何能够走到尽量多的白点。

从根节点开始 DFS。每经过一条边就让 $step$ 减一。若当前 $step \ge dis_v$，则表示从 $v$ 能到达某个白点，则更新 $step=\max(k-dis_v,step)$，让剩余的步数尽可能的多。

如果 $step=0$，则必须在当前节点落地。若该节点是黑点，则让 $black$ 加一，然后让 $step$ 刷新为 $k$。若该节点是白点，则在这里之前一定会到达一个白点使得让 $step$ 刷新为 $k$。由此我们也能得出，当 $step=0$ 时，当前落地的节点一定为黑点。

计算结束后，如果当前的节点强制落地，需要加上这个节点的代价，因为最终停留位置也视作一次落地。最终 $black$ 即为这道题目的答案。

## Code:
```cpp
#include<bits/stdc++.h>
#define int long long
#define I_love_ch ios::sync_with_stdio(0)
#define China cin.tie(0)
#define France cout.tie(0)
#define ch_France return 0
using namespace std;
struct node{
	int u,fa,step,black;
};
int dis[1000010],ans[1000010],stp[1000010],n,k,t;
char ch[1000010];
vector<int> g[1000010];
signed main(){
	I_love_ch;
	China;
	France;
	cin>>t;
	while(t--){
		cin>>n>>k;
		for(int i=1;i<=n;i++){
			cin>>ch[i];
		}
		for(int i=1;i<=n;i++){
			g[i].clear();
			dis[i]=0x7fffffff;
		}
		for(int i=1;i<n;i++){
			int u,v;
			cin>>u>>v;
			g[u].push_back(v);
			g[v].push_back(u);
		}
		queue<int> q;
		for(int i=1;i<=n;i++){
			if(ch[i]=='1'){
				dis[i]=0;
				q.push(i);
			}
		}
		while(!q.empty()){
			int u=q.front();
			q.pop();
			for(auto v:g[u]){
				if(dis[v]!=0x7fffffff) continue;
				dis[v]=dis[u]+1;
				q.push(v);
			}
		}
		stack<node> st;
		st.push((node){1,0,k,0});
		while(!st.empty()){
			node st_node=st.top();
			st.pop();
			int u=st_node.u,fa=st_node.fa,step=st_node.step,black=st_node.black;
			ans[u]=black;
			stp[u]=step;
			for(auto v:g[u]){
				if(v==fa) continue;
				int nowstep=step-1;
				int nowblack=black;
				if(nowstep>=dis[v]) nowstep=max(k-dis[v],nowstep);
				if(nowstep==0){
					if(ch[v]=='0') nowblack++;
					nowstep=k;
				}
				st.push((node){v,u,nowstep,nowblack});
			}
		}
		for(int i=2;i<=n;i++){
			if(stp[i]==k) cout<<ans[i]<<" ";
			else{
				if(ch[i]=='0') cout<<ans[i]+1<<" ";
				else cout<<ans[i]<<" ";
			}
		}
		cout<<"\n";
	}
	ch_France;
}
```
