人机验证题。

记鱼当前的智力为 $v_i$。

首先肯定是用 A 操作尽快地使得 $C_i-v_i$ 构成的序列不降，然后就可以用 B 操作达到想要的状态。

所以问题就是，给定区间的 $C$ 序列，每次操作形如给一个位置减 $D$ 问最少减多少次使得序列不降。

假若只回答一个区间，考虑从左往右扫一下，相当于做若干次对前缀所有大于某个数的位置不断减去 $D$ 直到小于等于这个数，这样做显然操作次数最少了，也就是我们只需要快速知道这个过程的答案就行。

考滤从左往右扫描线，这个修改看似比较诡异，不好维护，但是大力观察一下修改的形式，你发现，存在一些段中的数会在一次修改中产生相同的变化量，形式化的表达：假若区间 $[l,r]$ 已经满足 $C$ 序列不降，并且任意 $i \in [l,r)$ 都满足 $C_{i+1}-C_i < D$，那么在一次修改中，区间 $[l,r]$ 内每个位置都会做相同次数的减去 $D$ 操作。我们把这样的段叫做一个绑定的段。

知道了这些就好做了，每次扫描线加入一个 $r$ 的时候， 从后往前扫描所有绑定的段，当一个绑定的段不会被修改时，显然后面的段也不会被修改了于是就停止，注意到所有被扫描过的绑定的段都会被合并为一个段，所以直接用 vector 暴力维护就行，线段树维护下修改，时间复杂度 $O((n+q) \log n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn = 3e5+114;
int tr[maxn<<2],tag[maxn<<2],mi[maxn<<2];
void pushup(int cur){tr[cur]=tr[cur<<1]+tr[cur<<1|1],mi[cur]=min(mi[cur<<1],mi[cur<<1|1]);}
//tr 受到的标记与 tag/mi 相反
//mi 受到的标记*D
int D;
void pushdown(int cur,int lt,int rt){
    if(tag[cur]!=0){
        int mid=(lt+rt)>>1;
        tr[cur<<1]-=tag[cur]*(mid-lt+1),mi[cur<<1]+=tag[cur]*D,tag[cur<<1]+=tag[cur];
        tr[cur<<1|1]-=tag[cur]*(rt-mid),mi[cur<<1|1]+=tag[cur]*D,tag[cur<<1|1]+=tag[cur];
        tag[cur]=0;
    }
}
int ask(int cur,int lt,int rt,int l,int r){
    if(r<lt||rt<l) return 0;
    if(l<=lt&&rt<=r) return tr[cur];
    pushdown(cur,lt,rt);
    int mid=(lt+rt)>>1;
    return ask(cur<<1,lt,mid,l,r)+ask(cur<<1|1,mid+1,rt,l,r);
}
void add(int cur,int lt,int rt,int l,int r,int c){
    if(r<lt||rt<l) return ;
    if(l<=lt&&rt<=r){
        tr[cur]-=c*(rt-lt+1),mi[cur]+=c*D,tag[cur]+=c;
        return ;
    }
    pushdown(cur,lt,rt);
    int mid=(lt+rt)>>1;
    add(cur<<1,lt,mid,l,r,c),add(cur<<1|1,mid+1,rt,l,r,c),pushup(cur);
}
int askmin(int cur,int lt,int rt,int l,int r){
    if(r<lt||rt<l) return 1e18;
    if(l<=lt&&rt<=r) return mi[cur];
    pushdown(cur,lt,rt);
    int mid=(lt+rt)>>1;
    return min(askmin(cur<<1,lt,mid,l,r),askmin(cur<<1|1,mid+1,rt,l,r));
}
vector< pair<int,int> > que;//
int ans[maxn];
vector< pair<int,int> > Q[maxn];
int a[maxn],n,q;
//连续段首尾的 a 维护出真实值
void build(int cur,int lt,int rt){
    if(lt==rt){
        mi[cur]=a[lt];
        tr[cur]=0;
        return ;
    }
    int mid=(lt+rt)>>1;
    build(cur<<1,lt,mid),build(cur<<1|1,mid+1,rt),pushup(cur);
}
signed main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>D;
    for(int i=1;i<=n;i++) cin>>a[i];
    build(1,1,n);
    cin>>q;
    for(int i=1;i<=q;i++){
        int l,r;
        cin>>l>>r,Q[r].push_back(make_pair(l,i));
    }
    for(int r=1;r<=n;r++){
        int endv=a[r];
        while(que.size()>0&&a[que.back().second]>endv){
            int cnt=(a[que.back().second]-endv+D-1)/D;
            add(1,1,n,que.back().first,que.back().second,-cnt);
            a[que.back().first]-=D*cnt;
            endv=a[que.back().first];
            que.pop_back();
        }
        if(que.size()==0) que.push_back(make_pair(1,r));
        else que.push_back(make_pair(que.back().second+1,r));
        for(pair<int,int> query:Q[r]) ans[query.second]=(askmin(1,1,n,query.first,r)>=0?ask(1,1,n,query.first,r):-1);
    }
    for(int i=1;i<=q;i++) cout<<ans[i]<<"\n";
    return 0;
}
```
