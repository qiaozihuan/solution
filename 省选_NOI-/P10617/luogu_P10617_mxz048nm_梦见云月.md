🦌

或许我是啥子？但我怎么想不到高妙做法？沃难过。

从 $1$ 开始跑最短路，求出 $2\sim n$ 的 $dis$ 数组，考虑如果非法是怎样的？

必要条件是 $dis_x=dis_y$，这一点是显然的，放到最短路树上会很直观。

但是并不是充要条件，因为结构不是最短路树，而更可能是最短路 DAG，因此我们还需要判断有多少个能够散开。

看上去很网络流啊，所以保留最短路 DAG，然后对于每组 $dis$ 相等的直接建图，跑一下最大流就好了，注意汇点是 $1$。

感觉应该有更加美妙的做法，可惜我没想到。

```cpp
inline bool cmp(int x,int y){
	return dis[x]<dis[y];
}
signed main(){
	……
	dij();
	for (int x=1;x<=n;x++){
		for (int i=0;i<vec[x].size();i++){
			int v=vec[x][i].first;
			int w=vec[x][i].second;
			if (dis[v]==dis[x]+w){
				g.push_back(make_pair(v,x));
			}
		}
	}
	
	sort(p+1,p+c+1,cmp);
	S=n+1;
	T=1;
	
	int ans=0;
	for (int i=1;i<=c;){
		int j=i;
		while (j<=c && dis[p[j]]==dis[p[i]]){
			j++;
		}
		j--;
		int dw=dis[p[i]];
		for (int k=1;k<=S;k++){
			he[k]=0;
			now[k]=0;
		}
		tot=1;
		for (int k=i;k<=j;k++){
			add(S,p[k],1);
			add(p[k],S,0);
		}
		for (int k=0;k<g.size();k++){
			int x=g[k].first;
			int y=g[k].second;
			if (dis[y]>dw){
				continue;
			}
			add(x,y,1);
			add(y,x,0);
		}
		ans+=dinic();
		i=j+1;
	}
  ……
} 
```
