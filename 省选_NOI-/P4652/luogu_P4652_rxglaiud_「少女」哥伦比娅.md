# [题目传送门](https://www.luogu.com.cn/problem/P4652)

------------
# 思路：
首先任意环上的边一定不是必经边，答案为 ```B```。我们随便搞一颗原图的 ```dfs``` 树，那么非树边，和每条飞树边覆盖的树上的链都是 ```B```。在树上打链覆盖的标记即可。

然后是对于每个 $x$ 到 $y$ 有路的限制，我们直接在 $x$ 至 $lca$ 打向上走的标记，$lca$ 至 $y$ 打向下走的标记，最后判断一下就好了。

代码如下：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+10;
const int INF=0x3f3f3f3f;
struct Edge{
    int x,y;
}Es[N],queB[N];
int n,m,Q,tmplen,tagB[N],tagL[N],tagR[N],ans[N],fa_id[N],fir[N],nxt[N],son[N],id[N],tot,dep[N],anc[N][20];
bool in_t[N],vis_e[N],vis[N],is_rt[N];
void add(int x,int y,int z){
    son[++tot]=y; 
	id[tot]=z; 
	nxt[tot]=fir[x]; 
	fir[x]=tot;
}
void dfs1(int x){
    vis[x]=true;
    for(int j=fir[x];j;j=nxt[j]){
		if(!vis_e[id[j]]){
	        vis_e[id[j]]=true;
	        if(!vis[son[j]]){
				fa_id[son[j]]=id[j];
				in_t[id[j]]=true;
				dfs1(son[j]); 
			}else{
	            ans[id[j]]='B';
	            queB[++tmplen].x=x;
				queB[tmplen].y=son[j];
	        }
	    }
	}
}
void dfs_info(int x,int pre){
    anc[x][0]=pre; 
	for(int i=1;i<=18;i++){
		anc[x][i]=anc[anc[x][i-1]][i-1];
	}
    for(int j=fir[x];j;j=nxt[j]){
		if(in_t[id[j]]&&son[j]!=pre){
			dep[son[j]]=dep[x]+1;
			dfs_info(son[j],x);
		}
	}
}
int LCA(int x,int y){
    if(dep[x]<dep[y]){
		swap(x,y);
	}
    for(int i=18;i>=0;i--){
		if(dep[anc[x][i]]>=dep[y]){
			x=anc[x][i];
		}
	}
    if(x==y){
		return x;
	}
    for(int i=18;i>=0;i--){
		if(anc[x][i]!=anc[y][i]){
			x=anc[x][i];
			y=anc[y][i];
		}
	}
    return anc[x][0];
}
void dfs(int x,int pre){
    for(int j=fir[x];j;j=nxt[j]){
		if(in_t[id[j]]&&son[j]!=pre){
			dfs(son[j],x); 
			tagB[x]+=tagB[son[j]]; 
			tagL[x]+=tagL[son[j]]; 
			tagR[x]+=tagR[son[j]];
		}
	}
    if(tagB[x]){
		ans[fa_id[x]]='B';
	}else if(tagR[x]){
		ans[fa_id[x]]=Es[fa_id[x]].x==x?'R':'L';
	}else if(tagL[x]){
		ans[fa_id[x]]=Es[fa_id[x]].y==x?'R':'L';
	}else{
		ans[fa_id[x]]='B';
	}
}
signed main(){
    cin>>n>>m;
    for(int i=1;i<=m;i++){
        cin>>Es[i].x>>Es[i].y;
        add(Es[i].x,Es[i].y,i); 
		add(Es[i].y,Es[i].x,i);
    }
    for(int i=1;i<=n;i++){
		if(!vis[i]){
			is_rt[i]=true;
			dfs1(i);
			dfs_info(i,i);
		}
	}
    for(int i=1;i<=tmplen;i++){
		tagB[queB[i].x]++;
		tagB[queB[i].y]++;
		tagB[LCA(queB[i].x,queB[i].y)]-=2;
	}
    cin>>Q;
    for(int i=1,x,y,_lca;i<=Q;i++){
        cin>>x>>y; 
		_lca=LCA(x,y);
        tagR[x]++; 
		tagR[_lca]--;
        tagL[y]++; 
		tagL[_lca]--;
    }
    for(int i=1;i<=n;i++){
		if(is_rt[i]){
			dfs(i,i);
		}
	}
    for(int i=1;i<=m;i++){
		putchar(ans[i]);
	}
    return 0;
}
```
完结撒花~
