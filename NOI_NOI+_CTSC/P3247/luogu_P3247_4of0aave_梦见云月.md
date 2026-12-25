😡

这个东西看上去就很诡异，所以考虑暴力。

双重限度我们一般考虑排序一维，扫另一维，不妨令所有边按照 $a$ 从小到大排序。

对于每个查询，我们就可以快速找到 $a_i\le a_j$ 的边了，但是我们还要考虑 $b$，这咋办？

如果是一些有趣的东西我们就可以树状数组或者线段树维护一下，但是这里我们要维护的是图的结构，所以我们一定要找出具体的那些。

因此考虑分块，对于在扫描到当前块之前的边，再按照 $b$ 排序，此外在开始之前把询问也按照 $b$ 排序，这样我们就可以用双指针把所有合法位置找出来了。

注意到这还不够，还需要把当前块的合法边找出来，但是对于同一个块的其他查询，不一定也会有用，所以还需要可撤销并查集来维护。

为什么是并查集呢，因为只需要关心 $u,v$ 所在连通块的最大 $a,b$ 是否符合条件，因此随便搞搞就好了，难点并不在这里。

:::info[]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m;
struct node{
	int u,v,a,b;
}edge[1000005]; 

struct Node{
	int u,v,a,b,id;
}ask[100005];

int ans[100005];

int B;
int q;

int fa[100005];
int b[100005];
int dep[100005];
int wa[100005];
int wb[100005];

struct NODE{
	int x,y,dep,va,vb;
}st[100005];
int top;

inline bool cmp(Node x,Node y){
	if (x.b!=y.b){
		return x.b<y.b;
	}
	return x.a<y.a;
} 
inline bool ccc(node x,node y){
	if (x.a!=y.a){
		return x.a<y.a;
	}
	return x.b<y.b;
}
inline bool ccp(node x,node y){
	if (x.b!=y.b){
		return x.b<y.b;
	}
	return x.a<y.a;
}
inline int find(int x){
	if (x==fa[x]){
		return x;
	}
	return find(fa[x]);
}
inline int query(int p){
    int x=find(ask[b[p]].u);
	int y=find(ask[b[p]].v);
    if(x!=y){
    	return 0;
	}
    if(wa[x]!=ask[b[p]].a || wb[x]!=ask[b[p]].b){
    	return 0;
	}
    return 1;
}
inline void del(int p){
    int x=st[p].x;
	int y=st[p].y;
    fa[y]=y;
	dep[x]=st[p].dep;
	wa[x]=st[p].va;
	wb[x]=st[p].vb;
	return;
}
inline void merge(int x,int y,int a,int b){
	x=find(x);
	y=find(y);
    if(dep[x]<dep[y]){
    	swap(x,y);
	}
    st[++top]=(NODE){x,y,dep[x],wa[x],wb[x]};
    wa[x]=max(wa[x],a);
	wb[x]=max(wb[x],b);
    if(x==y){
    	return;
	}
    fa[y]=x;
	dep[x]=max(dep[x],dep[y]+1);
    wa[x]=max(wa[x],wa[y]);
	wb[x]=max(wb[x],wb[y]);
	return;
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	B=sqrt(m);
	for (int i=1;i<=m;i++){
		cin>>edge[i].u>>edge[i].v>>edge[i].a>>edge[i].b;
		
	}
	
	cin>>q;
	for (int i=1;i<=q;i++){
		cin>>ask[i].u>>ask[i].v>>ask[i].a>>ask[i].b;
		ask[i].id=i;
	}
	
	sort(edge+1,edge+m+1,ccc);
	sort(ask+1,ask+q+1,cmp);
	
	for (int i=1;i<=m;i+=B){
		int tot=0;
		
        for(int j=1;j<=n;j++){
        	fa[j]=j;
			wa[j]=-1;
			wb[j]=-1;
			dep[j]=0;
		}
		
		for (int j=1;j<=q;j++){
			if (edge[i].a<=ask[j].a && (i+B>m || ask[j].a<edge[i+B].a)){
				b[++tot]=j;
			}
		}
		if (!tot){
			continue;
		}
		if (i!=1){
			sort(edge+1,edge+i,ccp);
		}
		int pos=1;
		for (int j=1;j<=tot;j++){
			while (pos<i && edge[pos].b<=ask[b[j]].b){
				merge(edge[pos].u,edge[pos].v,edge[pos].a,edge[pos].b);
				pos++;
			}
            top=0;
            for (int k=i;k<i+B && k<=m;k++){
            	if (edge[k].a<=ask[b[j]].a && edge[k].b<=ask[b[j]].b){
            		merge(edge[k].u,edge[k].v,edge[k].a,edge[k].b);
				}
			}
            ans[ask[b[j]].id]=query(j);
            while (top){
            	del(top--);
			}
		}
	}
	
	for (int i=1;i<=q;i++){
		if (ans[i]){
			cout<<"Yes\n";
		}
		else{
			cout<<"No\n";
		}
	}
	
	
	return 0;
}
```
