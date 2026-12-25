~~对比了一下其他题解，发现是比较神金的做法。~~

只需对每个质数判断区间内是否有多个被点亮的倍数。

令 $B=\sqrt n$，分类讨论。

对于 $\le B$ 的质数，直接用 log 数据结构维护。我们知道质数个数为 $O(\frac{B}{\log B})$，因此复杂度为 $O(qB)=O(q\sqrt n)$。

对于 $>B$ 的质数，我们知道每个数最多只能对应一个，本质上是问区间内是否有重复点亮元素。用 log 数据结构维护每个点亮位置前一个相同点亮位置，查询就是求区间最值，时间复杂度 $O(q\log n)$。

综上，时间复杂度 $O(q\sqrt n)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l),qwp=(r);i<=qwp;i++)
#define per(i,r,l) for(int i=(r),qwp=(l);i>=qwp;i--)
#define repll(i,l,r) for(ll i=(l),qwp=(r);i<=qwp;i++)
#define perll(i,r,l) for(ll i=(r),qwp=(l);i>=qwp;i--)
#define UQ(hsh,hc) (sort((hsh)+1,(hsh)+1+(hc)),(hc)=unique((hsh)+1,(hsh)+1+(hc))-(hsh)-1)
#define pb push_back
#define ins insert
#define clr clear
#define uset unordered_set
#define umap unordered_map
using namespace std;
namespace ax_by_c{
typedef long long ll;
const int N=1e6+5;
const int B=168+5;
bool np[N];
int p[N],pc,pc_,pp[N];
vector<int>ps[N];
void Init(int n){
    np[1]=1;
    rep(i,2,n){
        if(!np[i])p[++pc]=i;
        for(int j=1;j<=pc&&i*p[j]<=n;j++){
            np[i*p[j]]=1;
            if(!(i%p[j]))break;
        }
    }
    rep(i,1,pc){
        if((ll)p[i]*p[i]<=n){
            pc_=i;
            for(int j=p[i];j<=n;j+=p[i])ps[j].pb(i);
        }
        else for(int j=p[i];j<=n;j+=p[i])pp[j]=p[i];
    }
}
struct DS1{
    set<int>s;
    void ins(int x){
        s.ins(x);
    }
    void rem(int x){
        s.erase(s.find(x));
    }
    bool Q(int l,int r){
        auto p=s.lower_bound(l),q=p;
        if(p==s.end())return 0;
        q++;
        if(q==s.end())return 0;
        return l<=*p&&*q<=r;
    }
}S[B];
struct DS2{
    int tr[N*4];
    void pu(int u){
        tr[u]=max(tr[u<<1],tr[u<<1|1]);
    }
    void upd(int u,int l,int r,int p,int x){
        if(l==r){
            tr[u]=x;
            return ;
        }
        int mid=l+((r-l)>>1);
        if(p<=mid)upd(u<<1,l,mid,p,x);
        else upd(u<<1|1,mid+1,r,p,x);
        pu(u);
    }
    int Q(int u,int l,int r,int ql,int qr){
        if(ql<=l&&r<=qr)return tr[u];
        int mid=l+((r-l)>>1),res=0;
        if(ql<=mid)res=max(res,Q(u<<1,l,mid,ql,qr));
        if(mid+1<=qr)res=max(res,Q(u<<1|1,mid+1,r,ql,qr));
        return res;
    }
}tr;
int n,q;
set<int>pos[N];
void add(int x){
    for(auto y:ps[x])S[y].ins(x);
    if(pp[x]){
        int t=pp[x],p=0,q=0;
        pos[t].ins(x);
        auto it=pos[t].find(x);
        if(it!=pos[t].begin())it--,p=*it,it++;
        it++;if(it!=pos[t].end())q=*it;it--;
        if(p)tr.upd(1,1,n,x,p);
        if(q)tr.upd(1,1,n,q,x);
    }
}
void rem(int x){
    for(auto y:ps[x])S[y].rem(x);
    if(pp[x]){
        int t=pp[x],p=0,q=0;
        auto it=pos[t].find(x);
        if(it!=pos[t].begin())it--,p=*it,it++;
        it++;if(it!=pos[t].end())q=*it;it--;
        pos[t].erase(it);
        tr.upd(1,1,n,x,0);
        if(q)tr.upd(1,1,n,q,p);
    }
}
bool Q(int l,int r){
    rep(i,1,pc_)if(S[i].Q(l,r))return 1;
    if(tr.Q(1,1,n,l,r)>=l)return 1;
    return 0;
}
bool a[N];
void slv(int _csid,int _csi){
    scanf("%d %d",&n,&q);
    Init(n);
    rep(_,1,q){
        char op;
        scanf(" %c",&op);
        if(op=='S'){
            int x;
            scanf("%d",&x);
            if(!a[x])add(x);
            else rem(x);
            a[x]^=1;
        }
        if(op=='C'){
            int l,r;
            scanf("%d %d",&l,&r);
            if(Q(l,r))puts("DA");
            else puts("NE");
        }
    }
}
void main(){
	// ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int T=1,csid=0;
	// scanf("%d",&csid);
	// scanf("%d",&T);
	rep(i,1,T)slv(csid,i);
}
}
int main(){
	string __name="";
	if(__name!=""){
		freopen((__name+".in").c_str(),"r",stdin);
		freopen((__name+".out").c_str(),"w",stdout);
	}
	ax_by_c::main();
	return 0;
}
/*
g++ -std=c++14 -O2 -Wall -Wextra "-Wl,--stack=200000000" A.cpp -o A.exe
A.exe
*/
```
