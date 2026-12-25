### P17894 [ICPC 2026 Nanchang I] The Meaning of the World
题意：一个支持单点修改的括号序列求区间最长括号匹配序列。

首先我们看到单点修改，区间查询，我们尝试往线段树的方向去思考。

思考一下如何将两端区间合并。我们先忽略已经匹配上的括号，剩下的区间一定长这样：

$))))))(((((($

那么我们设一个区间的**未匹配**左括号个数为 $lnum$，其中最靠**右**的位置为 $lpos$；一个区间的**未匹配**右括号个数为 $rnum$，其中最靠**左**的位置为 $rpos$。
 
令当前区间为 $a$，左区间为 $b$，右区间为 $c$，那么显然b的未匹配左括号可以与c的未匹配右括号两两配对。

下面我们以 $b_{lnum} > c_{rnum}$ 为例：   

因为b的左括号过多，所以c的所有未匹配右括号都会被消耗，那么有 $a_{rnum} = b_{rnum},a_{lnum} = (b_{lnum}-c_{rnum})+c_{lnum}$

实际上，跨过 $b,c$ 区间的匹配括号序列的范围就应当是从 $b$ **从右往左数**第 $c_{rnum}$ 个**左括号**到 $c$ **第一个未匹配的左括号**，不包含端点。

这两个端点即为从 $b,c$ 分界往左&往右遇到的第一个未匹配括号。

那么 $c$ 第一个未匹配的左括号是存储在 $c_{lpos}$ 里面的，这个很好办；$b$ 从右往左数第 $c_{rnum}$ 个左括号不能直接维护，但是这个可以直接线段树二分求出：

我们令左区间为 $[L,R]$，注意因为我们在询问的时候也会合并区间信息，所以 $[L,R]$ 不一定是线段树上的节点；那么我们在线段树上把它分成 $\log$ 个区间，从右往左去判断**后缀**剩余未匹配右端点的个数范围是否包含要求的排名，然后找到对应区间后进一步细分其左，右区间中的哪个包含所求位置。

注意在细分区间时未匹配括号数可能会由于左右未匹配括号的匹配而发生变化，要记得加回来。

同理，$b_{lnum},c_{rnum}$ 小于或者相等的时候也是用相似的方法处理。

时间复杂度 $O(n\log^2{n}+q\log^2{n})$

AC code
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<ll,ll> P;
const ll N = 2e5+5,mod = 1e9+7;
ll read(){
    char x = getchar();
    ll a = 1,ans = 0;
    while(x < '0'||x > '9'){
        if(x == '-'){
            a = -1;
        }x = getchar();
    }
    while(x >= '0'&&x <= '9'){
        ans = ans * 10 + x - '0';
        x = getchar();
    }
    return ans*a;
}
char s[N];
struct node{
    ll lnum,lpos,rnum,rpos,ans,l,r,id;
}tree[N*4];
ll get(ll id,ll l,ll r,ll k,ll op){
    if(l == r) return l;
    ll mid = l+r >> 1;
    if(op == 0){
        if(k > tree[id*2+1].lnum) return get(id*2,l,mid,k+tree[id*2+1].rnum-tree[id*2+1].lnum,op);
        else return get(id*2+1,mid+1,r,k,op);
    }else{
        if(k > tree[id*2].rnum) return get(id*2+1,mid+1,r,k+tree[id*2].lnum-tree[id*2].rnum,op);
        else return get(id*2,l,mid,k,op);
    }
}
P Get(ll id,ll l,ll r,ll x,ll y,ll k,ll op){
    if(x <= l && r <= y){
        if(op){
            if(tree[id].rnum < k) return make_pair(tree[id].lnum - tree[id].rnum,1ll);
        }else{
            if(tree[id].lnum < k) return make_pair(tree[id].rnum - tree[id].lnum,1ll);
        }
        return make_pair(get(id,l,r,k,op),0ll);
    }
    ll mid = l + r >> 1;
    if(y <= mid) return Get(id*2,l,mid,x,y,k,op);
    if(x > mid)  return Get(id*2+1,mid+1,r,x,y,k,op);
    if(op == 0){
        P t = Get(id*2+1,mid+1,r,x,y,k,op);
        if(!t.second) return t;
        k += t.first;
        P t2 =  Get(id*2,l,mid,x,y,k,op);
        if(t2.second)return make_pair(t.first + t2.first,1);
        else return t2;
    }else{
        P t = Get(id*2,l,mid,x,y,k,op);
        if(!t.second) return t;
        k += t.first;
        P t2 = Get(id*2+1,mid+1,r,x,y,k,op);
        if(t2.second)return make_pair(t.first + t2.first,1);
        else return t2;
    }
}
ll n,q;
void merge(node &a,node &b,node &c){
    a.ans = max(b.ans,c.ans);
    a.l = b.l,a.r = c.r;
    if(b.lnum > c.rnum){
        a.ans = max(a.ans,c.lpos-Get(1,1,n,b.l,b.r,c.rnum+1,0).first-1);
        a.lnum = c.lnum + b.lnum-c.rnum;a.lpos = b.lpos;
        a.rnum = b.rnum,a.rpos = b.rpos;
    }else if(b.lnum < c.rnum){
        a.ans = max(a.ans,Get(1,1,n,c.l,c.r,b.lnum+1,1).first-b.rpos-1);
        a.lnum = c.lnum;a.lpos = c.lpos;
        a.rnum = b.rnum+c.rnum-b.lnum,a.rpos = c.rpos;
    }else{
        a.ans = max(a.ans,c.lpos-b.rpos-1);
        a.rnum = b.rnum,a.rpos = b.rpos;
        a.lnum = c.lnum,a.lpos = c.lpos;
    }
}
void build(ll id,ll l,ll r){
    tree[id].l = l;
    tree[id].r = r;
    tree[id].id = id;
    if(l == r){
        if(s[l] == '(')tree[id].lnum ++,tree[id].lpos = l,tree[id].rpos = l-1;
        else tree[id].rnum ++,tree[id].lpos = l+1,tree[id].rpos = l;
        return;
    }
    ll mid = l+r >> 1;
    build(id*2,l,mid);
    build(id*2+1,mid+1,r);
    merge(tree[id],tree[id*2],tree[id*2+1]);
}
void add(ll id,ll l,ll r,ll x){
    if(l == r){
        if(s[l] == '(')
            tree[id] = {0,l+1,1,l,0,tree[id].l,tree[id].r,tree[id].id},s[l] = ')';
        else
            tree[id] = {1,l,0,l-1,0,tree[id].l,tree[id].r,tree[id].id},s[l] = '(';
        return;
    }
    ll mid = l+r >> 1;
    if(x <= mid)add(id*2,l,mid,x);
    else add(id*2+1,mid+1,r,x);
    merge(tree[id],tree[id*2],tree[id*2+1]);

}
node query(ll id,ll l,ll r,ll x,ll y){
    if(x <= l&&r <= y){
        return tree[id];
    }
    ll mid = l+r >> 1;
    if(y <= mid) return query(id*2,l,mid,x,y);
    else if(x > mid) return query(id*2+1,mid+1,r,x,y);
    else{
        node tmp,a = query(id*2,l,mid,x,y),b = query(id*2+1,mid+1,r,x,y);
        merge(tmp,a,b);
        return tmp;
    }
}
int main(){
    n = read(),q = read();
    scanf("%s",s + 1);
    build(1,1,n);
    while(q--){
        ll op = read(),x = read();
        if(op == 1){
            add(1,1,n,x);
        }else{
            ll y = read();
            printf("%lld\n",query(1,1,n,x,y).ans);
        }
    }
    return 0;
}
```
