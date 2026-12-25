### 题目大意

给你一个序列 $a_1,\dots,a_n$，求下面式子的值：

$$
\bigoplus\limits_{l=1}^{n}\bigoplus\limits_{r=l}^{n}\operatorname{mex}(l,r)
$$

其中 $\operatorname{mex}(l,r)$ 定义为在 $a_l,a_{l+1},...,a_r$ 中未出现的最小非负整数。

$\bigoplus$ 符号与 $\sum$ 符号的定义类似，求和变为求异或和。

---

### 思路

考虑先算出 $l=1$ 时 $\bigoplus\limits_{r=l}^{n}\operatorname{mex}(l,r)$ 的值，然后 $l$ 不断增大时计算 $l$ 的变化对这个式子的贡献。

由于左端点固定，设 $ans_r$ 为右端点为 $r$ 时的答案，即区间 $[l,r]$ 内的 $\operatorname{mex}$。

$l=1$ 时这个式子无疑是容易计算的，直接遍历一遍即可。

下面考虑 $l-1$ 到 $l$ 会对答案产生什么贡献。

容易发现 $a_{l-1}$ 没了。思考这有什么影响。

首先，如果存在 $x \ge l$ 使得 $a_x=a_{l-1}$，那么 $x$ 之后的 $ans_y$ 显然不会变。\
所以找到第一个这样的 $x$，我们要修改的区间的右端点就是 $x-1$ 了。

然后，少一个 $a_{l-1}$ 对 $ans_j \le a_{l-1}$ 的部分没有丝毫影响，这是显然的。\
注意到 $ans$ 显然单调不降，原因是增加一个数不会使 $\operatorname{mex}$ 减小。找到第一个 $j$ 使 $ans_j>a_{l-1}$，那么要修改的区间的左端点就是 $j$ 了。

再考虑所谓的修改。其实就是赋值，将这一段区间的 $ans_i$ 全部改为 $a_{l-1}$。

我们需要一个数据结构维护以上信息。\
显然线段树再合适不过了。\
找第一个 $j$ 使 $ans_j>a_{l-1}$ 可以在线段树上维护一个最大值解决。\
区间赋值可以直接做。\
算答案可以维护区间异或和。\
找修改区间的右端点可以用 vector 维护每个值的出现位置。\
然后就结束了。

上代码。\
码风比较抽象，凑合着看吧。
:::info[AC code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define N 1000010
vector<int>p[N];
int n,a[N],cnt,ton[N];
long long ans=0;
struct node{
    int tl,tr,v,lz;
    long long val;
}t[4*N];
void build(int i,int l,int r){
    t[i].tl=l,t[i].tr=r,t[i].lz=-1;
    t[i].v=0;t[i].val=0;
    if(l==r)return;
    int mid=(l+r)>>1;
    build(2*i,l,mid);
    build(2*i+1,mid+1,r);
}
void pushdown(int i){
    if(t[i].lz==-1)return;
    t[2*i].val=1LL*t[i].lz*((t[2*i].tr-t[2*i].tl+1)&1);
    t[2*i+1].val=1LL*t[i].lz*((t[2*i+1].tr-t[2*i+1].tl+1)&1);
    t[2*i].v=t[i].lz;
    t[2*i+1].v=t[i].lz;
    t[2*i].lz=t[i].lz;
    t[2*i+1].lz=t[i].lz;
    t[i].lz=-1;
}
void add(int i,int l,int r,int w){
    if(t[i].tl>r || t[i].tr<l)return;
    if(t[i].tl>=l && t[i].tr<=r){
        t[i].v=w;
        t[i].val=1LL*w*((t[i].tr-t[i].tl+1)&1);
        t[i].lz=w;
        return;
    }
    pushdown(i);
    add(2*i,l,r,w);
    add(2*i+1,l,r,w);
    t[i].v=max(t[2*i].v,t[2*i+1].v);
    t[i].val=t[2*i].val^t[2*i+1].val;
}
long long query(int i,int l,int r){
    if(t[i].tl>r || t[i].tr<l)return 0;
    if(t[i].tl>=l && t[i].tr<=r)return t[i].val;
    pushdown(i);
    return query(2*i,l,r)^query(2*i+1,l,r);
}
//线段树维护区间赋值和区间异或和
int find(int i,int l,int x){
    if(t[i].tr<l || t[i].v<=x)return -1;
    if(t[i].tl==t[i].tr)return t[i].tl;
    pushdown(i);
    int res=find(2*i,l,x);
    if(res!=-1)return res;
    return find(2*i+1,l,x);
}//找到第一个ans>x的位置
int Find(int x,int l){
    int pos=lower_bound(p[x].begin(),p[x].end(),l)-p[x].begin();
    if(pos>=p[x].size())return n+1;
    return p[x][pos];
}//找到下一个x所在位置
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n;build(1,1,n);
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=1;i<=n;i++)p[a[i]].push_back(i);
    for(int r=1;r<=n;r++){
        ton[a[r]]++;while(ton[cnt])cnt++;
        add(1,r,r,cnt);ans^=cnt;
    }//先扫出l=1时的ans数组并放进线段树
    for(int l=2;l<=n;l++){
        //删去a[l-1]
        int nxt=Find(a[l-1],l)-1;
        int lst=find(1,l,a[l-1]);
        if(lst>0 && lst<=nxt)add(1,lst,nxt,a[l-1]);
        //判断修改区间是否合法
        ans^=query(1,l,n);
    }
    cout<<ans<<"\n";
    return 0;
}
```
:::
