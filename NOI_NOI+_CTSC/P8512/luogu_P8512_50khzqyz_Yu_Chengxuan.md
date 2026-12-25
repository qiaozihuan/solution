首先我们考虑询问 $l=r$ 的情况，这种情况直接 ODT 即可，不会的出门左转[板子题](https://www.luogu.com.cn/problem/CF896C)。

再发现询问是可差分的，于维护一个可以支持区间历史最大值和区间加的线段树是可以对序列做扫描线。

我们可以把询问挂在 $r$ 上，维护时间轴上每一个点的贡献，在每次修改时减去之前的贡献，在往后加上新增的贡献，询问就是这一段时间的贡献，bit 维护即可。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

inline int read(){
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&& ch<='9'){x=(x<<3)+(x<<1)+ch-48;ch=getchar();}
	return x*f;
}
const int N = 1e6 + 10 ,inf = 1e9;
int n,m,q,k,l[N],r[N],w[N];
struct bit{
    #define lb(x) x&(-x)
    int t[N];
    int qry(int l,int r){
        int res=0;
        r++;
        for (;r;r-=lb(r)) res+=t[r];
        for (;l;l-=lb(l)) res-=t[l];
        return res;
    }
    void add(int x,int w){
        x++;
        for (;x<=n+1;x+=lb(x)){
        	t[x]+=w;
		} 
    }
}bit;
struct ODT{
    struct node{
        int l,r,t;
        int w;
        bool operator <(const node &y) const {
            return l < y.l;
        }
    };
    set<node> s;
    void init(){
    	s.insert({0,m+1,0,0}); 
	}
    auto split(int x){
        auto it=s.lower_bound({x,0,0,0});
        if (it!=s.end() && it->l==x) return it;
        it--;
        int l=it->l,r=it->r,t=it->t;
        int w=it->w;
        s.erase(it);
        s.insert({l,x-1,t,w});
        return s.insert({x,r,t,w}).first;
    }
    void assign(int l,int r,int t,int w){
        auto itr=split(r+1),itl=split(l);
    	for (auto it=itl;it!=itr;it++){
    		bit.add(it->t,-(it->r-it->l+1)*it->w);
		}
		s.erase(itl,itr);
		bit.add(t,(r-l+1)*w);
        s.insert({l,r,t,w});
    }
}t;
struct node{
	int l,t;
};
vector<node> ask[N];
int ans[N];
signed main(){
	n=read(),m=read(),q=read(); 
	for (int i=1;i<=n;i++){
		l[i]=read(),r[i]=read(),w[i]=read();
	}
	for (int i=1;i<=q;i++){
		int l=read(),r=read();
		ask[r].push_back({l,i});
	}
	t.init();
	for (int i=1;i<=n;i++){
		t.assign(l[i],r[i],i,w[i]);
		for (auto it:ask[i]){
			ans[it.t]=bit.qry(it.l,i);
		}
	}
	for(int i=1;i<=q;i++){
		printf("%lld\n",ans[i]);
	}
}
```
