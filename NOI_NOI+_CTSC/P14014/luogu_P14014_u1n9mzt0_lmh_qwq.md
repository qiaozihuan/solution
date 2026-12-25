首先暴力模拟第一轮的移动，这样我们可以知道每个位置上的袋鼠在一轮之后移动到哪个位置，以及途中的合并情况。具体地，可以构造出一个森林，其中每个节点要么是叶节点（代表一开始的袋鼠），要么有两个儿子（代表左右两边发生了合并）。记录合并的时间以及左右两个子树的大小。

需要记录每个时刻的合并次数。

之后根据一轮中的移动建内向基环树（例如：$(x,y)$ 经过一轮移动到 $(x',y')$，则连边 $(x,y)\rightarrow (x',y')$）。每个节点上初始有一只袋鼠；如果一轮开始时它的所有子节点上都没有袋鼠，则一轮之后这个点上就没有袋鼠了。

这个删点的过程类似拓扑排序，记录 $deg=0$ 的节点，每次删一层即可。删点时需要在记录合并情况的森林上更新一条链，及时删除不需要的节点并更新对应时刻的合并次数。

显然这样的删点过程至多进行 $nm$ 轮，每次在森林上进行链更新至多更新 $k+1$ 个点。

时间复杂度 $O(nmk)$，空间复杂度 $O(nm+k)$。

话说回来，为什么要注意不同寻常的空间限制？

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll int
const ll N=200007,M=207;
int n,m,k,board[N],a[N],ans[N],now,fa[N],id[N],to[N],deg[N],dif[M],ok[N<<1],p[N<<1],tim[N<<1],lson[N<<1],rson[N<<1],cnt[N<<1],nV;
char s[N],op[N];
inline int getfa(int x){
	return x==fa[x]?x:fa[x]=getfa(fa[x]);
}
inline int ID(int x,int y){
	return (x-1)*m+y;
}
struct queue{
	int a[N],l,r,r2;
	queue(){l=0;r=0;r2=0;}
	inline bool empty(){
		return l==r;
	}
	inline void push(int x){
		a[r2++]=x;
		if (r2==N){
			r2=0;
		}
	}
	inline void update(){
		r=r2;
	}
	inline int pop(){
		int x=a[l++];
		if (l==N){
			l=0;
		}
		return x;
	}
}q;
void prework(){
	nV=now;
	static int b[N];
	auto move=[&](int x,int y,int t){
//		cout<<"move "<<t<<' '<<x<<' '<<y<<endl;
		if (a[x]==0){
			return;
		}
//		cout<<"move "<<t<<' '<<x<<' '<<y<<endl;
		if (b[y]==0){
			b[y]=a[x];return;
		}
		x=a[x];y=b[y];
		fa[x]=y;
		tim[++nV]=t;++dif[t];
		cnt[nV]=cnt[lson[nV]=id[x]]+cnt[rson[nV]=id[y]];
		ok[nV]=1;
		p[id[x]]=p[id[y]]=nV;
		id[y]=nV;
	};
	for (int t=1;t<=k;++t){
		if (op[t]=='R'){
			for (int i=1;i<=n;++i){
				move(ID(i,m),ID(i,m),t);
				for (int j=m-1;j;--j){
					move(ID(i,j),ID(i,j+(bool)(board[ID(i,j+1)])),t);
				}
			}
		}
		if (op[t]=='L'){
			for (int i=1;i<=n;++i){
				move(ID(i,1),ID(i,1),t);
				for (int j=2;j<=m;++j){
					move(ID(i,j),ID(i,j-(bool)(board[ID(i,j-1)])),t);
				}
			}
		}
		if (op[t]=='U'){
			for (int i=1;i<=m;++i){
				move(ID(1,i),ID(1,i),t);
			}
			for (int i=2;i<=n;++i){
				for (int j=1;j<=m;++j){
					move(ID(i,j),ID(i-(bool)(board[ID(i-1,j)]),j),t);
				}
			}
		}
		if (op[t]=='D'){
			for (int i=1;i<=m;++i){
				move(ID(n,i),ID(n,i),t);
			}
			for (int i=n-1;i;--i){
				for (int j=1;j<=m;++j){
					move(ID(i,j),ID(i+(bool)(board[ID(i+1,j)]),j),t);
				}
			}
		}
		for (int i=1;i<=n*m;++i){
			a[i]=b[i];b[i]=0;
		}
	}
	for (int i=1;i<=n*m;++i){
		if (a[i]){
			to[a[i]]=board[i];
			++deg[board[i]];
		}
	}
	for (int i=1;i<=now;++i){
		if (!to[i]){
			to[i]=to[getfa(i)];
			++deg[to[i]];
		}
	}
}
bool solve(int t){
	for (int i=1;i<=k;++i){
		for (int j=1;j<=dif[i];++j){
			ans[--now]=t+i;
		}
	}
	if (q.empty()){
		return 1;
	}
	while(!q.empty()){
		int u=q.pop();
//		cout<<"pop "<<u<<endl;
		if ((--deg[to[u]])==0){
			q.push(to[u]);
		}
		while(u){
			if ((--cnt[u])==0){
				if (ok[p[u]]){
					ok[p[u]]=0;
					--dif[tim[p[u]]];
				}
			}
			u=p[u];
		}
	}
	q.update();
	return 0;
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>m>>k>>(op+1);
	for (int i=1,p=0;i<=n;++i){
		cin>>(s+1);
		for (int j=1;j<=m;++j){
			++p;
			if (s[j]&1){
				board[p]=a[p]=++now;
				ans[now]=-1;
				fa[now]=id[now]=now;
				cnt[now]=1;
			}
		}
	}
	ans[now]=0;
	prework();
	for (int i=1;i<=now;++i){
		if (deg[i]==0){
			q.push(i);
		}
	}
	q.update();
	int t=0;
	while(1){
		if (solve(t)){
			break;
		}
		t+=k;
	}
	for (int i=1;i<=n*m;++i){
		cout<<ans[i]<<'\n';
	}
	return 0;
}
```
