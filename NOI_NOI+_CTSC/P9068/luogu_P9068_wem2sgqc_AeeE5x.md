## 前言

这辈子学不会 CDQ 了。

提供一种看不懂高深题解的笨蛋做法。

## Solution

考虑刻画本质不同逆序对。

对于一个值 $x$，记录 $x$ 第一次出现的位置 $l_x$ 与最后一次出现的位置 $r_x$，则本质不同逆序对的数量可以记为满足 $x>y\ \land\ l_x < r_y$ 的 $(x,y)$ 点对数量。

即对于一个 $y$，查询满足上述条件的 $x$ 的数量。

这是一个二维数点状物，加上修改，因此考虑 CDQ 分治。

---

对于值 $x$，向平面内加入一个 $(x, l_x)$ 的点，同时加入了一个 $(x+1, r_x)$ 的询问，询问范围为横坐标 $\ge x+1$，纵坐标 $\le r_x$。

每次修改对 $l$ 和 $r$ 的影响都是 $O(1)$ 的，直接记录修改即可。

---

具体地，记录元组 $(type, x, y, time, f)$。

- 若 $type=0$ 表示此次操作为添加点。
- 若 $type=1$ 表示此次操作为添加询问。

$f=1$ 为此次添加的系数，为 $-1$ 则对应删除。

贡献分两种：之前的加点对当前询问、之前的询问对当前加点。

对这两种情况分别做两次 CDQ 即可。

注意时间戳的细节，不要将加点和询问放在同一个时间戳下，否则会出现神秘错误。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

class BinaryIndexTree{
    private:
        int n;
        vector<int> v;

    public:
        BinaryIndexTree(int _n=0):n(_n),v(_n+1,0){}
        void reset(int _n=0){*this=BinaryIndexTree(_n);}

        void modify(int x,int w){while(x<=n) v[x]+=w,x+=(x&-x);}
        int query(int x){
            int res=0;
            while(x) res+=v[x],x-=(x&-x);
            return res;
        }
        int query(int l,int r){return query(r)-query(l-1);}
}bit;

int n,m;
int a[100010],nowa[100010];

set<int> s[100010];
struct modifies{
    int x,y;
}b[100010];

#define ADD 0
#define QUERY 1

struct node{
    int type,x,y,time,f;
}q[600010];int qcnt;

long long Ans[200010];

void solve1(int l,int r){
    if(l==r) return;

    int mid=(l+r)>>1;
    solve1(l,mid),solve1(mid+1,r);

    int p=l;
    for(int i=mid+1;i<=r;i++) if(q[i].type==QUERY){
        while(p<=mid&&q[p].x>=q[i].x){
            if(q[p].type==ADD) bit.modify(q[p].y,q[p].f);
            p++;
        }
        Ans[q[i].time]+=bit.query(q[i].y)*q[i].f;
    }
    for(int i=l;i<p;i++) if(q[i].type==ADD) bit.modify(q[i].y,-q[i].f);

    inplace_merge(q+l,q+mid+1,q+r+1,[&](node x,node y){return x.x!=y.x?x.x>y.x:x.type<y.type;});
}

void solve2(int l,int r){
    if(l==r) return;

    int mid=(l+r)>>1;
    solve2(l,mid),solve2(mid+1,r);

    int p=l;
    for(int i=mid+1;i<=r;i++) if(q[i].type==ADD){
        while(p<=mid&&q[p].x<=q[i].x){
            if(q[p].type==QUERY) bit.modify(q[p].y,q[p].f);
            p++;
        }
        Ans[q[i].time]+=bit.query(q[i].y,n+1)*q[i].f;
    }
    for(int i=l;i<p;i++) if(q[i].type==QUERY) bit.modify(q[i].y,-q[i].f);

    inplace_merge(q+l,q+mid+1,q+r+1,[&](node x,node y){return x.x!=y.x?x.x<y.x:x.type>y.type;});
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i],nowa[i]=a[i];
    cin>>m;
    for(int i=1;i<=m;i++) cin>>b[i].x>>b[i].y;

    for(int i=1;i<=n;i++) s[a[i]].insert(i);
    for(int x=1;x<=n;x++) if(!s[x].empty()){
        q[++qcnt]={ADD,x,*s[x].begin(),0,1};
        q[++qcnt]={QUERY,x+1,*s[x].rbegin(),1,1};
    }

    for(int i=1;i<=m;i++){
        auto [pos,v_next]=b[i];
        int v_last=a[pos];

        if(s[v_last].size()==1u){
            q[++qcnt]={ADD,v_last,pos,i*2,-1};
            q[++qcnt]={QUERY,v_last+1,pos,i*2+1,-1};
            s[v_last].erase(pos);
        }else{
            if(pos==*s[v_last].begin()){
                q[++qcnt]={ADD,v_last,pos,i*2,-1};
                s[v_last].erase(pos);
                q[++qcnt]={ADD,v_last,*s[v_last].begin(),i*2,1};
            }else if(pos==*s[v_last].rbegin()){
                q[++qcnt]={QUERY,v_last+1,pos,i*2+1,-1};
                s[v_last].erase(pos);
                q[++qcnt]={QUERY,v_last+1,*s[v_last].rbegin(),i*2+1,1};
            }else s[v_last].erase(pos);
        }
        if(s[v_next].size()==0u){
            q[++qcnt]={ADD,v_next,pos,i*2,1};
            q[++qcnt]={QUERY,v_next+1,pos,i*2+1,1};
            s[v_next].insert(pos);
        }else{
            if(pos<*s[v_next].begin()){
                q[++qcnt]={ADD,v_next,*s[v_next].begin(),i*2,-1};
                s[v_next].insert(pos);
                q[++qcnt]={ADD,v_next,pos,i*2,1};
            }else if(pos>*s[v_next].rbegin()){
                q[++qcnt]={QUERY,v_next+1,*s[v_next].rbegin(),i*2+1,-1};
                s[v_next].insert(pos);
                q[++qcnt]={QUERY,v_next+1,pos,i*2+1,1};
            }else s[v_next].insert(pos);
        }
        a[pos]=v_next;
    }

    bit.reset(n+1);
    
    sort(q+1,q+1+qcnt,[&](node x,node y){return x.time!=y.time?x.time<y.time:x.x>y.x;});
    solve1(1,qcnt);

    sort(q+1,q+1+qcnt,[&](node x,node y){return x.time!=y.time?x.time<y.time:x.x<y.x;});
    solve2(1,qcnt);

    long long sum=0;
    for(int i=0;i<=m*2+1;i+=2) sum+=Ans[i]+Ans[i+1],cout<<sum<<"\n";
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
