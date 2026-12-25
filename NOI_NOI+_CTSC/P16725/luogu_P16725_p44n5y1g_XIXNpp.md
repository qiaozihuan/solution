### 思路

题目：找到最大的 $k$，检查是否存在一种输入顺序，使每个订单至少得到 $k$ 个座位

假设当前还剩一些订单，如果某个订单有至少 $k$ 个座位是**只有它覆盖的**，那么可以把这个订单放到最后输入。因为这些座位在前面的订单中都没有被占用，所以它一定能得到这 $k$ 个座位。

把它删掉后继续处理剩下的订单。

设每个座位当前被多少个订单覆盖为 $cnt$。

删除一个订单 $[l,r]$ 时：

* $cnt=1$ 的位置变成 $0$，没有意义；
* $cnt=2$ 的位置变成 $1$，于是它会变成另一个订单的独占座位；
* $cnt\ge3$ 的位置暂时不用管。

所以只需要在线段树中快速找出区间 $[l,r]$ 里所有原来 $cnt=2$ 的位置。

可以维护：

$$
v_i=cnt_i-2
$$

线段树维护区间最小值。删除一个订单时，对整个区间减一；如果最小值变成 $0$，就找到这些 $cnt=2$ 的位置。

每个位置维护当前所有覆盖它的订单编号的**异或和**。

如果这个位置原来只有两个订单 $x,y$，那么记录的是：

$$
x\oplus y.
$$

现在删除 $x$，剩下的订单就是：

$$
(x\oplus y)\oplus x=y.
$$

最后：

* 如果所有订单都能被这样删除，说明 $k$ 可行；
* 否则 $k$ 不可行。

答案具有单调性，所以二分 $k$。复杂度

$$
O((n+q)\log^2 n)
$$

怕被卡？注意到 $k$ 最大为 $\lfloor \frac{n}{q} \rfloor$，可以缩小枚举范围。复杂度

$$
O((n+q)\log n\log \lfloor \frac{n}{q} \rfloor)
$$

```cpp
#include<iostream>
#define ls (p<<1)
#define rs (p<<1|1)
#define mid (l+r>>1)
const int N=1000010,inf=1e9;
int n,q,k,tail,head;
int l[N],r[N],cv[N],xo[N],sc[N],qu[N],del[N];
int mi[N<<2],tag[N<<2],xt[N<<2];
void build(int p,int l,int r){
    tag[p]=xt[p]=0;
    if(l==r){
        mi[p]=cv[l]>=2?cv[l]-2:inf;
        return;
    }
    build(ls,l,mid);
    build(rs,mid+1,r);
    mi[p]=std::min(mi[ls],mi[rs]);
}
void chg(int p,int x,int y){
    mi[p]+=x;
    tag[p]+=x;
    xt[p]^=y;
}
void pdown(int p){
    if(tag[p]){
        chg(ls,tag[p],0);
        chg(rs,tag[p],0);
        tag[p]=0;
    }
    if(xt[p]){
        xt[ls]^=xt[p];
        xt[rs]^=xt[p];
        xt[p]=0;
    }
}
void upd(int p,int l,int r,int x,int y,int id){
    if(y<l||r<x||mi[p]>=inf/2)return;
    if(x<=l&&r<=y){
        chg(p,-1,id);
        return;
    }
    pdown(p);
    upd(ls,l,mid,x,y,id);
    upd(rs,mid+1,r,x,y,id);
    mi[p]=std::min(mi[ls],mi[rs]);
}
void take(int p,int l,int r,int x,int y,int id){
    if(y<l||r<x||mi[p]!=0)return;
    if(l==r){
        int o=xo[l]^xt[p]^id;
        if(++sc[o]==k)qu[tail++]=o;
        mi[p]=inf;
        tag[p]=0;
        return;
    }
    pdown(p);
    take(ls,l,mid,x,y,id);
    take(rs,mid+1,r,x,y,id);
    mi[p]=std::min(mi[ls],mi[rs]);
}
bool chk(){
    if(k==0)return 1;
    for(int i=1;i<=q;i++)sc[i]=del[i]=0;
    for(int i=1;i<=n;i++){
        if(cv[i]==1)sc[xo[i]]++;
    }
    build(1,1,n);
    tail=head=0;
    for(int i=1;i<=q;i++){
        if(sc[i]>=k)qu[tail++]=i;
    }
    while(head<tail){
        int id=qu[head++];
        if(del[id])continue;
        del[id]=1;
        take(1,1,n,l[id],r[id],id);
        upd(1,1,n,l[id],r[id],id);
    }
    return head==q;
}
int main(){
    std::ios::sync_with_stdio(0);
    std::cin.tie(0);
    int T;
    std::cin>>T;
    for(int mun=1;mun<=T;mun++){
        std::cin>>n>>q;
        for(int i=1;i<=n+1;i++)cv[i]=xo[i]=0;
        for(int i=1;i<=q;i++){
            std::cin>>l[i]>>r[i];
            cv[l[i]]++;
            cv[r[i]+1]--;
            xo[l[i]]^=i;
            xo[r[i]+1]^=i;
        }
        int c=0,x=0;
        for(int i=1;i<=n;i++){
            c+=cv[i];
            x^=xo[i];
            cv[i]=c;
            xo[i]=x;
        }
        int L=0,R=n/q,ans=0;
        while(L<=R){
            k=L+R>>1;
            if(chk()){
                ans=k;
                L=k+1;
            }else R=k-1;
        }
        std::cout<<"Case #"<<mun<<": "<<ans<<"\n";//不要忘了这个
    }
    return 0;
}
```
