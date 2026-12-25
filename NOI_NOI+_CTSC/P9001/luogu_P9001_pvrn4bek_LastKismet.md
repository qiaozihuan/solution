忽略已经完成配对的车，考虑每个车位上面的车向下面的车连边，那么一个颜色可以完成配对当且仅当其入度为 $0$ 且出度不超过 $1$，配对之后就可以将其出边删除。一个空位相当于可以自由删一条边。

注意到每个点度数不超过 $2$，所以生成图是由若干个环和 DAG 组成的。考虑按拓扑序处理 DAG。在所有入度为零的点中，出度为 $0$ 的处理掉会送你一个空位，出度为 $1$ 的直接删掉没有任何影响，出度为 $2$ 的需要消耗一个空位。剩下的就是环和存在出度大于 $2$ 的点的连通块。

你先考虑处理链状物连通块，只需要一个空位，顺序处理度数为 $2$ 的点，处理一个就会返回至少一个空位。再考虑剩下的环状物连通块，关心其出度为 $2$ 的点数 $c$，那么 $c\le 1$ 均只需一个空位，并且最终返回至少一个空位，$c\ge 2$ 的均只需两个空位，且最终返回至少两个空位，优先处理前一种再处理后一种即可。

代码对最后一部分的处理顺序是先处理了 $c\le 1$ 的，再处理 $c\ge 2$ 链状物连通块，最后处理 $c\ge 2$ 的环状物连通块，显然不影响正确性。

```cpp
const int N=2e5+5;

int n,m;
vec<int> g[N],G[N];
int id[N],od[N],don[N],vis[N];
pii p[N][2];int c[N],c2[N];
vec<int> fre,ds[N];

void dfs(int x,int z){
	vis[x]=1;c[z]+=od[x]==2,c2[z]+=od[x]==0;ds[z].pub(x);
	for(auto y:G[x])if(!vis[y])dfs(y,z);
}

vec<pii> ans;

void INIT(){}
void MAIN(){
	read(n,m);
	rep(i,1,m){
		int x,y;read(y,x);
		if(!y){fre.pub(i);continue;}
		if(x==y){don[x]=1;continue;}
		if(x){
			g[x].pub(y);++id[y],++od[x];
			p[x][c[x]++]={i,1};
		}
		p[y][c[y]++]={i,0};
	}
	rep(i,1,n)c[i]=0;
	rep(i,1,n)if(!don[i])if(!p[i][1].sec)swap(p[i][0],p[i][1]);
	// rep(i,1,n)for(auto j:g[i])cerr<<i<<" -> "<<j<<"\n";
	// cerr<<fre.size()<<"\n";
	rep(i,1,n)if(!id[i]&&!don[i]&&od[i]<=1){
		int x=i;
		while(!id[x]){
			if(!od[x]){
				ans.pub(p[x][1].fir,p[x][0].fir);
				fre.pub(p[x][1].fir);
				don[x]=1;
				break;
			}else{
				ans.pub(p[x][1].fir,p[x][0].fir);
				don[x]=1;
				--id[g[x].front()];
				x=g[x].front();
			}
		}
	}
	rep(i,1,n)if(!don[i])for(auto j:g[i])G[i].pub(j),G[j].pub(i);
	sto vec<int> rts;
	rep(i,1,n)if(!don[i]&&!vis[i])rts.pub(i),dfs(i,i);
	sort(rts.begin(),rts.end(),[&](int a,int b){return c[a]>1&&c[b]>1?c2[a]-c[a]>c2[b]-c[b]:c[a]<c[b];});
	for(auto I:rts){
		if(!c[I]){
			if(fre.empty())return put(-1);
			int J;
			for(auto x:G[I])if(g[x].back()==I)J=x;
			// cerr<<I<<" <-> "<<J<<"\n";
			ans.pub(p[I][0].fir,fre.back());--id[I],--od[J];p[J][1]={fre.back(),0},fre.pob();
			int x=I;
			while(!id[x]){
				if(!od[x]){
					ans.pub(p[x][1].fir,p[x][0].fir);
					fre.pub(p[x][1].fir);
					don[x]=1;
					break;
				}else{
					ans.pub(p[x][1].fir,p[x][0].fir);
					don[x]=1;
					--id[g[x].front()];
					x=g[x].front();
				}
			}
		}else{
			sto int q[N],hd,tl;
			reverse(ds[I].begin(),ds[I].end());
			for(auto i:ds[I])if(od[i]==2){
				hd=1,tl=0;q[++tl]=i;
				while(hd<=tl){
					int x=q[hd++];
					if(!od[x]){
						ans.pub(p[x][1].fir,p[x][0].fir);
						fre.pub(p[x][1].fir);
						don[x]=1;
					}else if(od[x]==1){
						ans.pub(p[x][1].fir,p[x][0].fir);
						don[x]=1;
						if(!--id[g[x].front()])q[++tl]=g[x].front();
					}else{
						if(fre.empty())return put(-1);
						ans.pub(p[x][0].fir,fre.back()),ans.pub(p[x][1].fir,fre.back());fre.pob();don[x]=1;
						for(auto y:g[x])if(!--id[y])q[++tl]=y;
					}
				}
			}
		}
	}
	put(ans.size());
	for(auto [a,b]:ans)println(a,b);
}
```
