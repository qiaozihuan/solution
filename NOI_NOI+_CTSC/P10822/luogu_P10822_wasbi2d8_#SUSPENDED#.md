考虑扫描线。

令 $lst_{a_i}$ 表示上一个 $a_i$ 出现的位置。

那加入 $a_i$ 时会使 $[l,i]$ 的颜色数 $+1$，也就是奇偶性发生变化，其中 $l \in (lst_{a_i},i]$。

我们需要可以维护区间异或和查询历史版本和的线段树，可以用矩阵，也可以更简单地用打两个标记的方法维护，更新和的时候需要加上两个标记分别乘上对应的出现次数的和。

代码：


```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
#define debug(x) cerr<<#x<<':'<<x<<endl
#define IOS ios::sync_with_stdio(0),cin.tie(0),cout.tie(0)
using namespace std;
const int N=1e6+5;
int n,m;
int a[N],tmp[N],lst[N],ans[N];
vector<int> p[N];
struct que{
    int l,r,id;
}q[N];
#define ls p<<1
#define rs p<<1|1
struct node{
    int len;
    int sum,cnt;
    int tag,tag0,tag1;
}tree[N<<2];
void add1(int p){
    tree[p].tag^=1;
    swap(tree[p].tag0,tree[p].tag1);
    tree[p].cnt=tree[p].len-tree[p].cnt;
}
void add2(int p,int tag0,int tag1){
    tree[p].sum+=tree[p].cnt*tag1+(tree[p].len-tree[p].cnt)*tag0;
    tree[p].tag0+=tag0,tree[p].tag1+=tag1;
}
void push_up(int p){
    tree[p].sum=tree[ls].sum+tree[rs].sum;
    tree[p].cnt=tree[ls].cnt+tree[rs].cnt;
}
void push_down(int p){
    if(tree[p].tag) add1(ls),add1(rs),tree[p].tag=0;
    if(tree[p].tag0||tree[p].tag1){
        add2(ls,tree[p].tag0,tree[p].tag1);
        add2(rs,tree[p].tag0,tree[p].tag1);
        tree[p].tag0=tree[p].tag1=0;
    }
}
void build(int p,int l,int r){
    tree[p].len=r-l+1;
    if(l==r) return;
    int mid=(l+r)>>1;
    build(ls,l,mid),build(rs,mid+1,r);
}
void change(int p,int l,int r,int ql,int qr){
    if(ql<=l&&r<=qr) return add1(p);
    push_down(p);int mid=(l+r)>>1;
    if(ql<=mid) change(ls,l,mid,ql,qr);
    if(qr>mid) change(rs,mid+1,r,ql,qr);
    push_up(p);
}
int ask(int p,int l,int r,int ql,int qr){
    if(ql<=l&&r<=qr) return tree[p].sum;
    push_down(p);int mid=(l+r)>>1,res=0;
    if(ql<=mid) res+=ask(ls,l,mid,ql,qr);
    if(qr>mid) res+=ask(rs,mid+1,r,ql,qr);
    return res;
}
signed main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
    IOS;
    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i],lst[i]=tmp[a[i]],tmp[a[i]]=i;
    cin>>m;
    for(int i=1;i<=m;i++) cin>>q[i].l>>q[i].r,q[i].id=i,p[q[i].r].push_back(i);
    build(1,1,n);
    for(int i=1;i<=n;i++){
        change(1,1,n,lst[i]+1,i),add2(1,0,1);
        for(int x:p[i]) ans[q[x].id]=ask(1,1,n,q[x].l,i);
    }
    for(int i=1;i<=m;i++) cout<<ans[i]<<endl;
    return 0;
}
```
