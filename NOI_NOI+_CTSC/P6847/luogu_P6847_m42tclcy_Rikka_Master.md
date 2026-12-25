~~这里有一只可爱猫猫，[bilibili @猫羽おかゆ](https://space.bilibili.com/3706969395300793)，请支持猫猫，关注猫猫谢谢喵。~~
## 题意
给定一颗 $n$ 个节点的树，以 $1$ 为根，其中 $m$ 个节点 $(m<n)$ 上有一个二元组 $(a_i,w_i)$，第 $t$ 天可以割去任意个子树，也可以不割，割后可以获得子树内所有 $a_i=t$ 的点的 $w_i$ 作为收益，$a_i=t$ 的点仅能在第 $t$ 天贡献收益。求可能的 $w$ 之和的最大值。
## 做法
这里给出一个比较神秘的大常数 $O(n\log^2 n)$ 的树剖加线段树合并的做法，不使用 trick，~~暂时没有看到相同的思路~~。

割子树可以看作割子树内的所有边，每一条边都有一个割去时间。若 $i$ 与 $fa_i$ 的连边在第 $a_i$ 天割去则答案加上 $w_i$。

一个比较容易想到的 DP，设 $f_{i,j}$ 表示 $i$ 与 $fa_i$ 的边在第 $j$ 的割去的最大收益。可以得到一个转移式子：

$$f_{i,j}=\sum_{x\in Son_i}{\max\limits_{k\le j}{f_{x,k}}}+[j=a_i]\times w_i$$

令 $g_{i,j}$ 为 $\max\limits_{k\le j}{f_{i,k}}$，则可以写成：

$$f_{i,j}=\sum_{x\in Son_i}{g_{x,j}}+[j=a_i]\times w_i$$

于是我们得到了一个 $O(n^2)$ 的做法，考虑如何优化她。

如果节点 $i$ 只有一个儿子，可以发现 $i$ 可以继承子节点的 $g$ 的一个前缀，需要更改的 $f$ 只有一个点，所以需要更改的 $g$ 是一个区间，剩下的又是一段后缀，直接继承。于是我们想到可以使用线段树维护 $g$。线段树二分找第一个大于 $g_{a[i]}+w_i$ 的 $g$，然后区间覆盖即可，剩下的直接继承，父子使用同一颗线段树。

推广到树上，可以直接树剖，每一条链使用一颗线段树，但空间还是可能会炸。

考虑有多个儿子的情况，发现每一个儿子的 $g$ 互不影响，可以直接合并到重儿子上，就回到了一个儿子的情况。直接 $O(n)$ 合并肯定不行，儿子一多直接爆炸。回到 $g$ 上，可以发现如果子树里不存在 $x$ 这个日期，$g_x$ 一定等于前面一个出现过的 $g_y$ 的值，保留它就毫无意义。去除掉这些，就可以发现，由于一条重链只有一个线段树，只会在链顶被合并，原树上每一个点只会被合并 $\log n$ 次，这样合并的复杂度就来到了 $O(n\log^2 n)$，空间复杂度来到了 $O(n\log n)$，十分的安全。

具体地说，先拿到轻儿子的所有区间，同时将重儿子线段树上没有的点添加上去，值为原来的值。然后对这些区间进行区间加。接着处理当前节点的值，没有就先添加进去，二分找区间，然后区间覆盖。可以看看代码理解一下。

答案即为 $1$ 的线段树中的最大值。

时间复杂度 $O(n\log^2 n)$，空间复杂度 $O(n\log n)$。能通过此题，改一改甚至能极限通过 P4577 [FJOI2018] 领导集团问题。

代码有一些难写。~~但猫猫真的很可爱。~~

::::success[Code]
```cpp
// Ciallo～ (∠・ω< )⌒★
// 雑魚～❤雑魚～❤
// 「爆ぜろリアル！弾けろシナプス！パニッシュメント......ディス、ワールド！」
// #pragma GCC optimize O(2)
#include<bits/stdc++.h>
using namespace std;
#define int long long
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
typedef pair<int,int> pp;
typedef array<int,2> arr2;
typedef array<int,3> arr3;
const int N=100005;
void read(int &x){
    int f=1;x=0;char s=getchar();
     while(s<'0'||s>'9'){if(s=='-')f=-1;s=getchar();}
     while(s>='0'&&s<='9'){x=x*10+s-'0';s=getchar();}
     x*=f;
}
int n,m,k,siz[N],top[N],son[N];
vector<int> g[N];
void kfc1(int i){
    siz[i]=1;
    for(auto j:g[i]){
        kfc1(j);
        siz[i]+=siz[j];
        if(siz[j]>siz[son[i]]) son[i]=j;
    }
}
void kfc2(int i,int zx){
    top[i]=zx;
    if(son[i]) kfc2(son[i],zx);
    for(auto j:g[i]){
        if(j==son[i]) continue;
        kfc2(j,j);
    }
}
int rt[N],tot;
struct Node{
    int l,r,v,tg,ly;
}tr[N*200];
void pushup(int p){
    tr[p].v=max(tr[tr[p].l].v,tr[tr[p].r].v);
}
void pushdown(int p){
    int l=tr[p].l,r=tr[p].r;
    if(tr[p].ly){
        if(l){
            tr[l].v=tr[p].ly;
            tr[l].ly=tr[p].ly;
            tr[l].tg=0;
        }
        if(r){
            tr[r].v=tr[p].ly;
            tr[r].ly=tr[p].ly;
            tr[r].tg=0;
        }
        tr[p].ly=0;
    }
    if(tr[p].tg){
        if(l){
            tr[l].tg+=tr[p].tg;
            tr[l].v+=tr[p].tg;
        }
        if(r){
            tr[r].tg+=tr[p].tg;
            tr[r].v+=tr[p].tg;
        }
        tr[p].tg=0;
    }
}
int add(int s,int t,int c,int pos,int p){
    if(!p) p=++tot;
    if(s==t){
        tr[p].v+=c;
        return p;
    }
    pushdown(p);
    int mid=(s+t)>>1;
    if(pos<=mid) tr[p].l=add(s,mid,c,pos,tr[p].l);
    else tr[p].r=add(mid+1,t,c,pos,tr[p].r);
    pushup(p);
    return p;
}
pp find(int s,int t,int pos,int p){
    if(!p) return {0,-1};
    if(s==t) return {tr[p].v,s};
    pushdown(p);
    int mid=(s+t)>>1;
    pp ans;
    if(mid+1<=pos) ans=find(mid+1,t,pos,tr[p].r);
    if(ans.first!=0) return ans;
    return find(s,mid,pos,tr[p].l);
}
vector<pp> hv;
void dfs(int s,int t,int p,int id){
    if(!p) return;
    if(s==t){
        pp ff=find(1,k,s,rt[id]);
        if(ff.second!=s) rt[id]=add(1,k,ff.first,s,rt[id]);
        hv.push_back({s,tr[p].v});
        return;
    }
    pushdown(p);
    int mid=(s+t)>>1;
    dfs(s,mid,tr[p].l,id);
    dfs(mid+1,t,tr[p].r,id);
}
void change(int s,int t,int c,int l,int r,int p){
    if(!p) return;
    if(s>=l && t<=r){
        tr[p].v+=c;
        tr[p].tg+=c;
        return;
    }
    pushdown(p);
    int mid=(s+t)>>1;
    if(l<=mid) change(s,mid,c,l,r,tr[p].l);
    if(r>mid) change(mid+1,t,c,l,r,tr[p].r);
    pushup(p);
}
int find_m(int s,int t,int x,int p){
    if(!p || tr[p].v<x) return -1;
    if(s==t){
        return s;
    }
    pushdown(p);
    int mid=(s+t)>>1,l=tr[p].l,r=tr[p].r;
    int ans=-1;
    if(tr[l].v>=x) ans=find_m(s,mid,x,l);
    if(ans!=-1) return ans;
    return find_m(mid+1,t,x,r);
}
void cover(int s,int t,int c,int l,int r,int p){
    if(!p) return;
    if(s>=l && t<=r){
        tr[p].tg=0;
        tr[p].ly=c;
        tr[p].v=c;
        return;
    }
    int mid=(s+t)>>1;
    pushdown(p);
    if(l<=mid) cover(s,mid,c,l,r,tr[p].l);
    if(r>mid) cover(mid+1,t,c,l,r,tr[p].r);
    pushup(p);
}
arr3 a[N];
void solve(int i){
    for(auto j:g[i]) solve(j);
    for(auto j:g[i]){
        if(son[i]!=j){
            hv.clear();
            dfs(1,k,rt[top[j]],top[i]);
            if(hv.size()==0) continue;
            for(int kk=0;kk<(int)hv.size()-1;kk++){
                int l=hv[kk].first,r=hv[kk+1].first-1,w=hv[kk].second;
                change(1,k,w,l,r,rt[top[i]]);
            }
            int len=(int)hv.size()-1;
            change(1,k,hv[len].second,hv[len].first,k,rt[top[i]]);
        }
    }
    if(a[i][0]){
        pp ff=find(1,k,a[i][1],rt[top[i]]);
        int ss=ff.first+a[i][2];
        int r=find_m(1,k,ss,rt[top[i]])-1;
        if(ff.second!=a[i][1]){
            rt[top[i]]=add(1,k,0,a[i][1],rt[top[i]]);
        }
        if(r==-2) cover(1,k,ss,a[i][1],k,rt[top[i]]);
        else if(r>=a[i][1]) cover(1,k,ss,a[i][1],r,rt[top[i]]);
        
    }
}
signed main(){
    // freopen("magic.in","r",stdin);
    // freopen("magic.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    read(n);read(m);read(k);
    for(int x,i=2;i<=n;i++){
        read(x);
        g[x].push_back(i);
    }
    kfc1(1);kfc2(1,1);
    for(int v,d,w,i=1;i<=m;i++){
        read(v);read(d);read(w);
        a[v]={v,d,w};
    }
    solve(1);
    cout<<tr[rt[1]].v;
    return 0;
}
```
::::
