你是？不就板子叠叠乐嘛，和 A 题坐一桌。

容易想到先把所有桥拆掉，注意到目前拆掉的所有桥都是原基环树上枝条的边。那么剩下的一堆边双剩下一个原基环树环和若干个基环树点。

可以通过判断边数和点数是否相等从若干个边双中找到这个原基环树上的环。现在关键是要拆环。如果你不想像其他题解一样再写一个并查集去缩点找环，那么你可以像我一样再写两遍 Tarjan。具体地，对于原环上的每一条边 $(u,v)$ 在新图，必然有 $\deg u\ge3,\deg v\ge3$，但是注意到可能存在在一个点扩成的环上连续两个点都在原环上，所以不能直接根据 $\deg$ 的性质特判。但是注意到只要是 $\deg u\ge 3$ 的点必然在原环上，所以随便找到一个 $\deg\ge 3$ 的点拎出另外一个点 $\deg\ge 3$ 的边判断一下断掉这条边剩下的部分是否还是一个大边双。若不是，断的就是原环边；若是，断的不是原环边。

```cpp
void solve(){
	n=read(),m=read();
	idx=k=0;
	REP(i,1,n){
		E[i].clear();
		dfn[i]=low[i]=col[i]=sz[i]=0;
		cnt[i]=deg[i]=vis[i]=0;
	}
	REP(i,1,m){
		int u=read(),v=read();
		E[u].push_back(v);
		E[v].push_back(u);
	}
	tarjan(1,0);
	REP(u,1,n)for(auto v:E[u]){
		if(u>v||col[u]!=col[v])continue;
		++cnt[col[u]];
	} // 切割每一个边双
	p=0;
	REP(i,1,k)if(cnt[i]!=sz[i])p=i; // 通过判断点数边数是否一致找原环
	REP(i,1,n)if(col[i]==p)vis[i]=1;
	REP(u,1,n)for(auto v:E[u]){
		if(col[u]!=p||col[v]!=p||u>v)continue;
		++deg[u],++deg[v];
	}
	sz[p]=0;
	REP(u,1,n)for(auto v:E[u]){
		if(!p)break;
		if(!vis[u]||!vis[v])continue;
		if(deg[u]<3||deg[v]<3)continue; // 找到 deg>=3 的边
		U=min(u,v),V=max(u,v);
		if(check(u)){ // 判断剩下的是否是一个大边双
			REP(i,1,n)dfn[i]=low[i]=0;
			idx=0;
			tarjan3(u,0);
			break;
		}
	}
	writeln(k);
	REP(u,1,n)for(auto v:E[u]){
		if(col[u]==col[v]||u>v)continue;
		write_(col[u]),writeln(col[v]);
	}
}
```

彩蛋：Tunyu1s：写得一坨勾石。
