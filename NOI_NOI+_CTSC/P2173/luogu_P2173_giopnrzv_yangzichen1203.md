LCT 模版题。

我们发现本题的一个重要性质 $C\le10$，这启示我们直接建 $C$ 棵 LCT 来动态维护树上信息，就做完了。

注意要点，请注意 LCT 在 cut 时使用 findroot 函数而不是 access 函数，否则会 WA 50pts。

再介绍一个 C++ 小技巧：

如果你要多次一个数据结构，我推荐使用 class 进行封装。其优点是可以减少对外的接口数，防止不安全地直接修改内部数据，这里顺便推荐一下 [我的各种模版封装](https://www.luogu.com.cn/article/rctqsqmg)。
:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=j;i<=k;i++)
#define dFor(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
#define MAXN 10005
#define MAXM 100005
#define MAXC 11
#define endl '\n'
int n,m,c,q;
struct Edge{
	int v,w;
	bool operator <(Edge e)const{
		return v<e.v;
	}
};
vector<Edge> e[MAXN];
class LCT{
	private:
		struct Node{
			int son[2],fa,val,max;
			bool rev;
		}tr[MAXN];
		bool dir(int x){
			return tr[tr[x].fa].son[1]==x;
		}
		bool isroot(int x){
			return tr[tr[x].fa].son[dir(x)]!=x;
		}
		void rev(int x){
			if(!x) return ;
			tr[x].rev^=1;
			swap(tr[x].son[0],tr[x].son[1]);
		}
		void pushdown(int x){
			if(tr[x].rev){
				rev(tr[x].son[0]);
				rev(tr[x].son[1]);
				tr[x].rev=0;
			}
		}
		void pushup(int x){
			tr[x].max=max(max(tr[tr[x].son[0]].max,tr[tr[x].son[1]].max),tr[x].val);
		}
		void update(int x){
			if(!isroot(x)) update(tr[x].fa);
			pushdown(x);
		}
		void rotate(int x){
			int y=tr[x].fa,z=tr[y].fa;
			bool r=dir(x);
			if(!isroot(y)) tr[z].son[dir(y)]=x;
			tr[y].son[r]=tr[x].son[!r];
			tr[x].son[!r]=y;
			if(tr[y].son[r]) tr[tr[y].son[r]].fa=y;
			tr[y].fa=x;
			tr[x].fa=z;
			pushup(y);
		}
		void splay(int x){
			update(x);
			while(!isroot(x)){
				int f=tr[x].fa;
				if(!isroot(f)){
					rotate(dir(x)==dir(f)?f:x);
				}
				rotate(x);
			}
			pushup(x);
		}
		void access(int x){
			int y=0;
			while(x){
				splay(x);
				tr[x].son[1]=y;
				pushup(x);
				y=x;
				x=tr[x].fa;
			}
		}
	public:
		void makeroot(int x){
			access(x);
			splay(x);
			rev(x);
		}
		int findroot(int x){
			access(x);
			splay(x);
			pushdown(x);
			while(tr[x].son[0]){
				x=tr[x].son[0];
				pushdown(x);
			}
			splay(x);
			return x;
		}
		void link(int x,int y){
			makeroot(x);
			tr[x].fa=y;
		}
		void cut(int x,int y){
			makeroot(x);
			access(y);
			splay(y);
			tr[y].fa=tr[x].son[1]=0;
			pushup(x);
		}
		void modify(int x,int y){
			splay(x);
			tr[x].val=y;
			pushup(x);
		}
		void split(int x,int y){
			makeroot(x);
			access(y);
			splay(y);
		}
		int query(int u,int v){
			makeroot(u);
			if(findroot(v)!=u){
				return -1;
			}
			split(u,v);
			return tr[v].max;
		}
}lct[MAXC];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>c>>q;
	For(i,1,n){
		int x;
		cin>>x;
		For(j,0,c){
			lct[j].modify(i,x);
		}
	}
	For(i,1,m){
		int u,v,w;
		cin>>u>>v>>w;
		e[u].push_back({v,w});
		e[v].push_back({u,w});
		lct[w].link(u,v);
	}
	int tot=0;
	while(q--){
		int op;
		cin>>op;
		if(op==0){
			int x,y;
			cin>>x>>y;
			For(j,0,c){
				lct[j].modify(x,y);
			}
		}else if(op==1){
			tot++;
			int u,v,w;
			cin>>u>>v>>w;
			int posu=-1,posv=-1;
			int cntu=0,cntv=0;
			for(size_t i=0;i<e[u].size();i++){
				Edge E=e[u][i];
				if(E.v==v){
					posu=i;
					cntu++;
				}
				if(E.v!=v&&E.w==w){
					cntu++;
				}
			}
			if(posu==-1){
				cout<<"No such edge."<<endl;
				continue;
			}
			if(e[u][posu].w==w){
				cout<<"Success."<<endl;
				continue;
			}
			for(size_t i=0;i<e[v].size();i++){
				Edge E=e[v][i];
				if(E.v==u){
					posv=i;
					cntv++;
				}
				if(E.v!=u&&E.w==w){
					cntv++;
				}
			}
			if(cntu>2||cntv>2){
				cout<<"Error 1."<<endl;
				continue;
			}
			lct[w].makeroot(u);
			if(lct[w].findroot(v)==u){
				cout<<"Error 2."<<endl;
				continue;
			}
			lct[e[u][posu].w].cut(u,v);
			lct[w].link(u,v);
			e[u][posu].w=w;
			e[v][posv].w=w;
			cout<<"Success."<<endl;
		}else{
			tot++;
			int c,u,v;
			cin>>c>>u>>v;
			cout<<lct[c].query(u,v)<<endl;
		}
	}
	return 0;
}
```
