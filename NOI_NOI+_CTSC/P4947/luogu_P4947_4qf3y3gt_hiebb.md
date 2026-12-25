树上操作，想到树剖。\
假如现在只有一种后缀名，那么我们先按照 dfn 排序，然后要做的就相当于
- 区间删除，等价于区间赋 $0$。
- 区间和。

这可以用线段树高效维护。\
现在有多种后缀名，上面的思路稍加扩展，用 map 给每种字符串转化为一个值（可以认为是离散化），每种后缀名开一颗线段树即可。\
设 $K=\sum k$，则时间复杂度为 $O(m\log n\log K)$，空间复杂度为 $O(K)$。\
顺带提一嘴，map 可以用 hash 优化一点，但其实差不多。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
int n,m,cnt;
unordered_map<string,int>id;
vector<int>g[N];
struct Segment{
    int siz;
    vector<int>d,s,pos;
    void pushup(int k,int ls,int rs){
        s[k]=s[ls]+s[rs];
    }
    void build(int k,int L,int R){
        s[k]=R-L+1;
        if(L==R) return ;
        int ls=k<<1,rs=ls|1,mid=(L+R)>>1;
        build(ls,L,mid),build(rs,mid+1,R);
    }
    void upd(int k,int L,int R,int l,int r){
        if(d[k]) return ;
        if(l<=L&&R<=r){
            d[k]=1,s[k]=0;
            return ;
        }
        int ls=k<<1,rs=ls|1,mid=(L+R)>>1;
        if(l<=mid) upd(ls,L,mid,l,r);
        if(mid<r) upd(rs,mid+1,R,l,r);
        pushup(k,ls,rs);
    }
    int qry(int k,int L,int R,int l,int r){
        if(d[k]) return 0;
        if(l<=L&&R<=r) return s[k];
        int ls=k<<1,rs=ls|1,mid=(L+R)>>1,s=0;
        if(l<=mid) s+=qry(ls,L,mid,l,r);
        if(mid<r) s+=qry(rs,mid+1,R,l,r);
        return s;
    }
    void update(int l,int r){
        int L=lower_bound(pos.begin(),pos.end(),l)-pos.begin()+1;
        int R=upper_bound(pos.begin(),pos.end(),r)-pos.begin();
        if(L<=R) upd(1,1,siz,L,R);
    }
    int query(int l,int r){
        int L=lower_bound(pos.begin(),pos.end(),l)-pos.begin()+1;
        int R=upper_bound(pos.begin(),pos.end(),r)-pos.begin();
        if(L<=R) return qry(1,1,siz,L,R);
        return 0;
    }
}tr[N];
int fa[N],siz[N],dep[N],son[N],dfn[N],top[N],tot;
void dfs1(int x,int f){
	fa[x]=f,dep[x]=dep[f]+1,siz[x]=1;
	for(auto y:g[x]){
		if(y==f) continue ;
		dfs1(y,x);
		siz[x]+=siz[y];
		if(siz[y]>siz[son[x]]) son[x]=y;
	}
}
void dfs2(int x,int ftop){
	top[x]=ftop;
	tot++,dfn[x]=tot;
	if(son[x]) dfs2(son[x],ftop);
	for(auto y:g[x]){
		if(y==fa[x]||y==son[x]) continue ;
		dfs2(y,y);
	}
}
void upd(Segment &tr,int x,int y){
	while(top[x]!=top[y])
		if(dep[top[x]]>dep[top[y]]) tr.update(dfn[top[x]],dfn[x]),x=fa[top[x]];
		else tr.update(dfn[top[y]],dfn[y]),y=fa[top[y]];
    tr.update(min(dfn[x],dfn[y]),max(dfn[x],dfn[y]));
}
int qry(Segment &tr,int x,int y){
	int s=0;
	while(top[x]!=top[y]){
		if(dep[top[x]]>dep[top[y]]) s+=tr.query(dfn[top[x]],dfn[x]),x=fa[top[x]];
		else s+=tr.query(dfn[top[y]],dfn[y]),y=fa[top[y]];
	}
	return s+tr.query(min(dfn[x],dfn[y]),max(dfn[x],dfn[y])); 
}
int ID(string &x){
    return id[x]?id[x]:id[x]=++cnt;
}
void build(){
    dfs1(1,0);
    dfs2(1,1);
    for(int i=1;i<=cnt;i++){
        for(int &j:tr[i].pos) j=dfn[j];
        sort(tr[i].pos.begin(),tr[i].pos.end());
        tr[i].siz=tr[i].pos.size();
        tr[i].d.resize(tr[i].siz<<2),tr[i].s.resize(tr[i].siz<<2);
        tr[i].build(1,1,tr[i].siz);
    }
}
int query1(int x,int y){
    int deldep=dep[x]+dep[y];
    while(top[x]!=top[y])
		if(dep[top[x]]>dep[top[y]]) x=fa[top[x]];
		else y=fa[top[y]];
    return deldep-2*min(dep[x],dep[y]);
}
int query2(int x,int y,string &s){
    s=s.substr(2);
    return qry(tr[ID(s)],x,y);
}
int update(int x,int y,string &s){
    s=s.substr(2);
    int d=qry(tr[ID(s)],x,y);
    upd(tr[ID(s)],x,y);
    return d;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<n;i++){
        int x,y;
        cin>>x>>y;
        g[x].push_back(y);
        g[y].push_back(x);
    }
    for(int i=1;i<=n;i++){
        int k;
        string s;
        cin>>k;
        while(k--) cin>>s,tr[ID(s)].pos.push_back(i);
    }
    build();
    while(m--){
        string op1,op2,s;
        int x,y;
        cin>>op1>>op2>>x>>y;
        if(op1=="del") cin>>s,cout<<update(x,y,s)<<'\n';
        else if(op2=="/p") cout<<query1(x,y)<<'\n';
        else cin>>s,cout<<query2(x,y,s)<<'\n';
    }
    return 0;
}
```
~~话说这题真的有紫吗？~~
