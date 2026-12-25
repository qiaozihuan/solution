考虑如何把判断刻画成可维护的信息。不难发现，它本质是让我们找 $(\sum_{i=l}^r a_ix_i)=v$ 的一组解。依据裴蜀定理，我们知道 $\gcd(a_l,\dots,a_r)|v$ 是有解的充要条件。于是我们将问题转化成了求区间 $\gcd$。

先考虑不带插入删除。那么这题就是 [P10463 Interval GCD](https://www.luogu.com.cn/problem/P10463)，经典的差分线段树的应用，即 $\gcd(a_l,a_{l+1},\dots,a_{r})=\gcd(a_l,b_{l+1},b_{l+2},\dots,b_r)$，其中 $b_i=a_i-a_{i-1}$。这是容易通过更相减损术推出来的。

在此基础上考虑插入删除，发现其实就是把线段树搬到平衡树上的过程。于是这道题就做完了，只需平衡树维护真实值，差分值，子树 $\gcd$ 就行了。

代码比较复杂，要想清楚每个变量是干嘛用的。不要搞混差分和原值。

```cpp
#include<bits/stdc++.h>
#define int long long
#define gcd __gcd
#define rep(i,a,b) for(int i=a;i<=b;++i)
#define debug(x) cerr<<#x<<'='<<x<<'\n'
using namespace std;
const int N=2e5+5;
int n,q;
int a[N];
mt19937 rnd(19260817);
struct node{
    int ls,rs,sz,num,val,key,g,add;
}t[N];
struct FHQ_Treap{
    int rt,tot,x,y,z;
    stack<int>trash;
    FHQ_Treap(){tot=0;}
    inline int newnode(int x){
        int id;
        if(!trash.empty()) id=trash.top(),trash.pop();
        else id=++tot;
        t[id]={0,0,1,x,0,rnd(),0,0};
        return id;
    }
	inline void pushup(int u){
		t[u].sz=t[t[u].ls].sz+t[t[u].rs].sz+1;
        t[u].g=gcd(gcd(t[t[u].ls].g,t[t[u].rs].g),t[u].val);
	}
    inline void addtag(int u,int x){
        t[u].num+=x,t[u].add+=x;
    }
    inline void pushdown(int u){
        if(!t[u].add) return;
        if(t[u].ls) addtag(t[u].ls,t[u].add);
        if(t[u].rs) addtag(t[u].rs,t[u].add);
        t[u].add=0;
    }
	void split(int u,int k,int &x,int &y){
		if(!u){
			x=y=0;
			return;
		}
		pushdown(u);
		if(t[t[u].ls].sz<k){
			x=u;
			split(t[u].rs,k-t[t[u].ls].sz-1,t[u].rs,y);
		}else{
			y=u;
			split(t[u].ls,k,x,t[u].ls);
		}
		pushup(u);
	}
	int merge(int x,int y){
		if(!x||!y) return x+y;
		if(t[x].key<t[y].key){
			pushdown(x);
			t[x].rs=merge(t[x].rs,y);
			pushup(x);
			return x;
		}else{
			pushdown(y);
			t[y].ls=merge(x,t[y].ls);
			pushup(y);
			return y;
		}
	}
    inline int getid(int p){
        split(rt,p-1,x,y),split(y,1,y,z);
        int ans=y;
        rt=merge(merge(x,y),z);
        return ans;
    }
    inline int getg(int l,int r){
        split(rt,l-1,x,y),split(y,r-l+1,y,z);
        int ans=t[y].g;
        rt=merge(merge(x,y),z);
        return ans;
    }
	inline void insert(int p,int k){
        int id=newnode(k);
        t[id].val=t[id].g=k-t[getid(p)].num;
        split(rt,p,x,z),split(z,1,y,z);
        if(y) t[y].val=t[y].g=t[y].num-k;
        rt=merge(merge(x,id),merge(y,z));
	}
    inline void remove(int p){
        int pre=t[getid(p-1)].num;
        split(rt,p,x,y),split(y,1,y,z);
        t[y].val=t[y].g=t[y].num-pre;
        rt=merge(merge(x,y),z);
        split(rt,p-1,x,y),split(y,1,y,z),trash.push(y);
        rt=merge(x,z);
    }
    inline void update(int l,int r,int k){
        split(rt,l-1,x,y),split(y,r-l+1,y,z);
        addtag(y,k);
        rt=merge(merge(x,y),z);
        split(rt,l-1,x,y),split(y,1,y,z);
        t[y].val+=k,t[y].g+=k;
        rt=merge(merge(x,y),z);
        split(rt,r,x,y),split(y,1,y,z);
        if(y) t[y].val-=k,t[y].g-=k;
        rt=merge(merge(x,y),z);
    }
    inline int query(int l,int r){
        return gcd(t[getid(l)].num,getg(l+1,r));
    }
}tr;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>q;
    rep(i,1,n){
        cin>>a[i];
        tr.insert(i-1,a[i]);
    }
    while(q--){
        char op;cin>>op;
        if(op=='I'){
            int x,k;
            cin>>x>>k;
            tr.insert(x,k);
        }else if(op=='D'){
            int x;cin>>x;
            tr.remove(x);
        }else if(op=='A'){
            int l,r,x;
            cin>>l>>r>>x;
            tr.update(l,r,x);
        }else{
            int l,r,x;
            cin>>l>>r>>x;
            int g=tr.query(l,r);
            if(x%g==0) cout<<"YES\n";
            else cout<<"NO\n";
        }
    }
    return 0;
}
```
