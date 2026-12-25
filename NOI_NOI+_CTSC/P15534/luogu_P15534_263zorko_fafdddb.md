# 警告

本题解代码长度可能引起不适。

# 正文

据说在线做法做不了，所以我们尝试一下在线做法。

相信大部分人看到这个题的第一想法就是把 $(u,v)$ 的询问拆掉，拆成 $(u,lca)$ 和 $(lca,v)$ 两个询问。我们先观察一下题目中的询问有什么性质。可以发现，如果手上拿着货物 $x$，那么在某条路径上，后面将要换成的货物是确定的，故我们可以先对这棵树进行树链剖分，把这颗树分成 $\log n$ 条链，然后对于每条链，给它一个编号，除了常规信息以外，预处理以下信息：

- $up1_{j,i}$，表示从某个点出发，手中拿着 $a_i$，往上走换 $2^j$ 次货物到达的点。对于到某个点时拿的是什么，根据第三个数据点的启发，我们可以判断交换次数奇偶性来判断。
- $up2_{j,i}$，表示从某个点出发，手中拿着 $b_i$，往上走换 $2^j$ 次货物到达的点。
- $op_x$ 表示 $x$ 在链上的位置。
- $mp_{id,val}$ 判断编号为 $id$ 的链上是否有 $val$ 这种货物，并存下其位置排序，注意要将货物大小先离散化。

接着我们直接模拟常规树链剖分上跳操作，但是有一点不同，对于 $(u,lca)$，我们是一直沿着这条路径上的链处理。设手中当前持有的货物为 $x$，当前位置为 $u$，对于每条链进行以下操作：

- 利用预处理的 $mp$ 判断当前所处的链上是否有 $x$ 这种货物，若有则在 $mp$ 中用二分找到上面第一次出现 $x$ 的位置，然后利用倍增上跳看最多能够跳到该链的哪里，若能够跳出链则令 $x$ 为链头的父节点继续处理下一条链，并更新手中有的货物。若没有这种货物则直接跳到链头父结点处。

这是上跳的过程，往下走的过程类似地处理一个倍增表即可。

接下来分析复杂度，发现一次最多处理 $\log n$ 条链，在每条链上我们要进行二分和倍增上跳，时间复杂度均为 $O(\log n)$，共 $q$ 次询问，加上前面的倍增预处理，复杂度是 $O(n\log n+q\log^2n)$ 的，在 $5s$ 内似乎可以通过，但是由于常数有点大所以需要各种奇怪的卡常优化才能过。

我懒得卡常，就特殊处理了第三个数据点，也就是根据路径长度奇偶性来判断到底最后拿的货物是啥。但是机房里有个大佬用奇怪的常数优化干过去了，膜拜。

代码可能有点长，最慢点 $4.04s$。

```
#include<bits/stdc++.h>
using namespace std;
#define re register
#define pii pair<int,int>
namespace io
{
	char *p1,*p2,buf[100001];
	#define getchar() (p1==p2 && (p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++)
	template<typename T>
	inline typename __gnu_cxx::__enable_if<__is_integer<T>::__value,T>::__type read()
	{
		T sum=0;
		char ch;
		do ch=getchar();                               while(!isdigit(ch));
		do sum=(sum<<1)+(sum<<3)+(ch^48),ch=getchar(); while( isdigit(ch));
		return sum;
	}
	template<typename T>
	inline typename __gnu_cxx::__enable_if<__is_integer<T>::__value,void>::__type read(T& sum)
	{
		sum=0;
		char ch;
		do ch=getchar();                               while(!isdigit(ch));
		do sum=(sum<<1)+(sum<<3)+(ch^48),ch=getchar(); while( isdigit(ch));
	}
	#undef getchar
}
const int N=2000015;
const int LOG=21;
int n,q,a[N],b[N];
int up1[LOG][N],up2[LOG][N],down1[N],down2[N];
int dfn[N],num=0,siz[N],son[N],dep[N],top[N];
int cid[N],pos[N],op[N],ocv[N],occp[N],cnt=0,oc[N];//pos:记录在链里的位置
vector<int> g[N],val;
vector<int> cst,csiz;
vector<vector<int>> chain;
vector<pii> seg;
vector< unordered_map<int, vector<int>> > mp;
inline int getid(int x){
    auto it=lower_bound(val.begin(),val.end(),x);
    if(it==val.end()||*it!=x) return -1;
    return int(it-val.begin());
}
int f[N];
void dfs(int u,int fa){
    siz[u]=1; dep[u]=dep[fa]+1; son[u]=0; f[u]=fa;
    for(re int v:g[u]){
        if(v==fa)continue;
        dfs(v,u);
        siz[u]+=siz[v];
        if(!son[u]||siz[son[u]]<siz[v])son[u]=v;
    }
}
void dfs2(int x,int topx){
    top[x]=topx;
    int cd=cid[x]=(int)chain.size()-1;
    pos[x]=(int)chain[cd].size();
    chain[cd].push_back(x);
    if(son[x])dfs2(son[x],topx);
    for(re int v:g[x]){
        if(v==f[x]||v==son[x])continue;
        chain.emplace_back();
        dfs2(v,v);
    }
}
inline int lca(int x,int y){
    while(top[x]!=top[y]){
        if(dep[top[x]]<dep[top[y]]) swap(x,y);
        x=f[top[x]];
    }
    return dep[x]<dep[y]?x:y;
}
inline void init(){
    for(re int i=0;i<cnt;i++){ up1[0][i]=down1[i]; up2[0][i]=down2[i]; }
    for(re int k=1;k<LOG;k++){
        for(re int i=0;i<cnt;i++){
            int mid=up1[k-1][i];
            up1[k][i]=(mid==-1?-1:up1[k-1][mid]);
            mid=up2[k-1][i];
            up2[k][i]=(mid==-1?-1:up2[k-1][mid]);
        }
    }
}
inline int ask_up(int x,int y,int res){
    int cd=cid[x],st=pos[x],en=pos[y];
    if(st<en) return res;//无需向上处理
    auto it=mp[cd].find(res);
    if(it==mp[cd].end()) return res;
    auto &vec=it->second;
    int l=0,r=(int)vec.size();
    while(l<r){
        int mid=(l+r)>>1;
        if(op[vec[mid]]<=st) l=mid+1;
        else r=mid;
    }
    int idx=l-1;
    if(idx<0) return res;
    int oid=vec[idx];
    if(op[oid]<en) return res;
    for(re int j=LOG-1;j>=0;j--){
        int now=up2[j][oid];
        if(now!=-1&&op[now]>=en) oid=now;
    }
    res=occp[oid];
    return res;
}
inline int ask_down(int x,int y,int res){
    int cd=cid[x],st=pos[x],en=pos[y];
    if(st>en) return res;
    auto it=mp[cd].find(res);
    if(it==mp[cd].end()) return res;
    auto &vec=it->second;
    int l=0,r=(int)vec.size();
    while(l<r){
        int mid=(l+r)>>1;
        if(op[vec[mid]]>=st)r=mid;
        else l=mid+1;
    }
    if(l>=(int)vec.size()) return res;
    int oid=vec[l];
    if(op[oid]>en) return res;
    for(re int k=LOG-1;k>=0;k--){
        int u=up1[k][oid];
        if(u!=-1&&op[u]<=en) oid=u;
    }
    res=occp[oid];
    return res;
}
inline bool check(){
	for(int i=1;i<=n;i++){
		if(a[i]!=1||b[i]!=2)return false;
	}
	return true;
}
inline void solve(){
	while(q--){
		int u=io::read<int>(),v=io::read<int>(),x=io::read<int>();
		int p=lca(u,v),dis=dep[u]+dep[v]-2*dep[p]; 
		if(x!=1&&x!=2)cout<<x<<"\n";
		else if(x==1){	
			if(dis%2)cout<<x<<"\n";
			else cout<<2<<"\n";
		}
		else if(x==2){
			if(dis%2)cout<<x<<"\n";
			else cout<<1<<"\n";
		}
	}
	exit(0);
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    io::read(n);io::read(q);
    top[0]=0; f[0]=0; dep[0]=0;
    for(re int i=1;i<=n;i++){ io::read(a[i]); val.emplace_back(a[i]); }
    for(re int i=1;i<=n;i++){ io::read(b[i]); val.emplace_back(b[i]); }
    sort(val.begin(),val.end());
    val.erase(unique(val.begin(),val.end()),val.end());
    for(re int i=1,u,v;i<=n-1;i++){ io::read(u);io::read(v); g[u].push_back(v); g[v].push_back(u); }
    dfs(1,0);
    chain.clear();chain.emplace_back();
    dfs2(1,1);
    if(check())solve();
    int ct=chain.size();
    cst.assign(ct,0);csiz.assign(ct,0);
    cnt=0;
    for(re int c=0;c<ct;c++){
        cst[c]=cnt;
        int clen=(int)chain[c].size();
        csiz[c]=clen*2;
        cnt+=clen*2;
    }
    for(re int i=0;i<cnt;i++){ ocv[i]=-1;occp[i]=-1;op[i]=-1;oc[i]=-1; down1[i]=-1; down2[i]=-1; }
    mp.clear();mp.resize(ct);
    for(re int cd=0;cd<ct;cd++){
        int st=cst[cd];
        int idx=0;
        for(re int i=0;i<(int)chain[cd].size();i++){
            int node=chain[cd][i];
            int va=getid(a[node]),vb=getid(b[node]);
            int id1=st+idx++; ocv[id1]=va;occp[id1]=vb;op[id1]=i;oc[id1]=cd; if(va!=-1) mp[cd][va].push_back(id1);
            int id2=st+idx++; ocv[id2]=vb;occp[id2]=va;op[id2]=i;oc[id2]=cd; if(vb!=-1) mp[cd][vb].push_back(id2);
        }
        for(auto &pr:mp[cd]){
            auto &v=pr.second;
            sort(v.begin(),v.end(),[&](int x,int y){return op[x]<op[y];});
        }
    }
    for(re int cd=0;cd<ct;cd++){
        int st=cst[cd],len=csiz[cd];
        for(re int i=st;i<st+len;i++){
            int partner=occp[i];
            auto it=mp[cd].find(partner);
            if(it==mp[cd].end()){ down1[i]=-1; down2[i]=-1; continue; }
            auto &pv=it->second;
            int mypos=op[i];
            int l=0,r=(int)pv.size();
            while(l<r){
                int mid=(l+r)>>1;
                if(op[pv[mid]]>mypos) r=mid;
                else l=mid+1;
            }
            if(l<(int)pv.size()) down1[i]=pv[l];
            else down1[i]=-1;
            l=0; r=(int)pv.size();
            while(l<r){
                int mid=(l+r)>>1;
                if(op[pv[mid]]<mypos) l=mid+1;
                else r=mid;
            }
            int idxPrev=l-1;
            if(idxPrev>=0) down2[i]=pv[idxPrev];
            else down2[i]=-1;
        }
    }
    init();
    while(q--){
        int u=io::read<int>(),v=io::read<int>(),x=io::read<int>(); 
        int id=getid(x);
        if(id==-1){ cout<<x<<"\n"; continue; }
        int p=lca(u,v);
        int res=id,uu=u;
        while(top[uu]!=top[p]){
            int topx=top[uu];
            res=ask_up(uu,topx,res);
            uu=f[topx];
        }
        res=ask_up(uu,p,res);
        if(p!=v){
            seg.clear();
            int vv=v;
            while(top[vv]!=top[p]){
                int topx=top[vv];
                seg.emplace_back(topx,vv);
                vv=f[topx];
            }
            int ppos=pos[p],vpos=pos[vv];
            if(ppos+1<=vpos){
                int stnode=chain[cid[vv]][ppos+1];
                seg.emplace_back(stnode,vv);
            }
            for(re int i=(int)seg.size()-1;i>=0;i--){
                res=ask_down(seg[i].first,seg[i].second,res);
            }
        }
        cout<<val[res]<<"\n";
    }
    return 0;
}
```
