很深刻啊，不会做。

看起来不可做的东西，启示 `bitset`，同时也可以启示分块！！

---

首先有个弱智做法是 $O(\frac{nq}w)$ 的，需要卡空间，搞一些什么空间除常数时间乘常数的办法，但是显然不可能过。不提了。哦如果有人过了请务必踹一下我 /hsh

哦不对，首先应该是讲一些一些通用的转化。考虑到左子树一定会在右子树前全部输出了，于是可以直接先把左子树的大小作为边权挂到当前点指向右儿子的边上。

然后如果根是 $-1$ 那么两条通向儿子的边都是要加一个边权的，如果是 $0$ 则只加右儿子的边，否则就一个都不加。此时容易发现答案就是根链和。如果是单点修改，那我们可以轻松拍一个线段树之类的维护子树加单点和，于是就没了。但是这个是区间修改，而且修改的区间是纯纯混乱邪恶，那咋办？？

哦还是讲一下 `bitset` 咋做吧。你注意到修改的序列关于树来看是梦到啥说啥，于是可以直接去用两个 `bitset` 分别维护一个点给不给左儿子和右儿子贡献，然后每个点维护两个 `bitset` 表示这个点需要某点给左儿子贡献或者右儿子贡献，然后按位与一下把 $\text{popcount}$ 拎出来就没了。

时空应该都是爆炸的，这个题又不是追忆闹麻了。然后我到这里就不会了，人能有多菜？？？

考虑分块，搞一点**空间**复杂度 $O(n\sqrt n)$ 的做法。

你去对每个块维护对每个点的贡献，如果这个块是状态全部相等的话显然是容易完成的。修改整块于是就做完了，考虑怎么做散块。那散块的话肯定就是重构嘛，不妨直接拆成 $O(B)$ 个单点修改，直接对每个块分别维护一个 sgt 就做完了。

复杂度 $O(n\sqrt n\log n)$。

---

被卡掉了 /oh 而且卡常失败了 /oh

后面那堆东西维护的本质是区间加单点查，改造成差分变成单点加减前缀查询，sgt 换 bit 可以把空间压进限制，常数也更小不过只能拿到平方暴力分 /oh

bit 这个瓶颈很怄火啊，想要扔掉，但是你发现事实上是散块暴力 $O(n\sqrt n)$ 次单点修改，以及每次询问枚举块的 $O(n\sqrt n)$ 次前缀查询，现在的平衡应该是做到最好了，那咋办这里是地狱吗？？

来点小巧思，考虑到这个玩意操作居然是推平，诶诶 odt 占据大脑的来，你发现一步操作最多新出现 $O(1)$ 个散块，总共的散块数量是 $O(n)$ 的，于是我们把每个块的 bit 聚合到一起去维护，推平一个散块的时候直接暴力把这个块从 bit 里扔出去即可，复杂度也是对的。

于是这样虽然单点修改次数的复杂度不变，但是询问 bit 的次数降到了 $O(n)$ 啊，每次询问只需要问一次就可以了，于是拍个分块上去平衡到 $O(n\sqrt n)$，做完了。

---

数组访问要连续。

```cpp
#include<bits/stdc++.h>
#define B 320
#define N 100005
using namespace std;
int n,q;
int tr[N];
int Bb[B];
void upd(int l,int r,int v){
    if(l==0&&r==0)return;
    tr[l]+=v,tr[r+1]-=v;
    Bb[l/B]+=v,Bb[(r+1)/B]-=v;
}
int qry(int x){
    int ans=0;
    for(;x%B!=B-1&&x;x--)
    ans+=tr[x];
    if(x){
        x/=B;
        while(x>=0)ans+=Bb[x],x--;
    }
    return ans;
}
int l[N],r[N];
int ret[N];
int siz[N];
short a[N];
short b[B];
bitset<B>flg;
int dfn[N],dfnn,R[N];
short updd[N][2][B];
void dfsiz(int x){
    siz[x]=1;
    dfn[x]=++dfnn;
    if(l[x]){
        ret[l[x]]+=ret[x]+1;
        dfsiz(l[x]);
        siz[x]+=siz[l[x]];
    }
    if(r[x]){
        ret[r[x]]+=siz[l[x]]+ret[x]+1;
        dfsiz(r[x]);
        siz[x]+=siz[r[x]];
    }
    R[x]=dfnn;
}
void dfsiz2(int x){
    if(l[x]){
        for(int o=0;o<=1;o++)
        for(int id=0;id*B<=n;id++)
        updd[l[x]][o][id]=updd[x][o][id]-(id*B<=x&&x<(id+1)*B);
        dfsiz2(l[x]);
    }
    if(r[x]){
        for(int o=0;o<=1;o++)
        for(int id=0;id*B<=n;id++)
        updd[r[x]][o][id]=updd[x][o][id]-(id*B<=x&&x<(id+1)*B?o:0);
        dfsiz2(r[x]);
    }
}
void upd(int x,int v){
    int bb=x/B;
    if(flg[bb]){
        flg[bb]=0;
        for(int i=max(1,B*bb);i<B*(bb+1)&&i<=n;i++){
            a[i]=b[bb];
            if(a[i]==0)upd(dfn[l[i]],R[l[i]],-1);
            else if(a[i]==1)
            upd(dfn[l[i]],R[l[i]],-1),
            upd(dfn[r[i]],R[r[i]],-1);
        }
    }
    if(a[x]==0)upd(dfn[l[x]],R[l[x]],1);
    else if(a[x]==1)
    upd(dfn[l[x]],R[l[x]],1),
    upd(dfn[r[x]],R[r[x]],1);
    a[x]=v;
    if(a[x]==0)upd(dfn[l[x]],R[l[x]],-1);
    else if(a[x]==1)
    upd(dfn[l[x]],R[l[x]],-1),
    upd(dfn[r[x]],R[r[x]],-1);
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<=n;i++)a[i]=-1;
    for(int i=0;i*B<=n;i++)b[i]=-1,flg[i]=1;
    for(int i=1;i<=n;i++)cin>>l[i]>>r[i];
    dfsiz(1);
    dfsiz2(1);
    while(q--){
        int op;
        cin>>op;
        if(op==1){
            int l,r,x;
            cin>>l>>r>>x;
            while(l<=r&&l%B)upd(l,x),l++;
            while(l<=r&&r%B!=B-1)upd(r,x),r--;
            if(l<=r){
                l/=B,r/=B;
                for(int i=l;i<=r;i++){
                    if(!flg[i])
                    for(int j=i*B;j<i*B+B;j++)upd(j,-1);
                    flg[i]=1,b[i]=x;
                }
            }
        }else{
            int x;
            cin>>x;
            int sum=ret[x];
            for(int i=0;i*B<=n;i++)
            if(flg[i]&&b[i]!=-1)sum+=updd[x][b[i]][i];
            sum+=qry(dfn[x]);
            if(flg[x/B])a[x]=b[x/B];
            if(a[x]==-1)sum++;
            if(a[x]==0)sum+=1+siz[l[x]];
            if(a[x]==1)sum+=siz[x];
            cout<<sum<<'\n';
        }
    }
    return 0;
}
// 曾渴望 背起梦想
// 独自踏向 诗和远方
// 不迷茫 不慌张
// 心中只有 黎明和夕阳
// 今天开始 世界又会变成怎样
// 就算再累 再悲伤 
// 我还会奔赴下个前方
```
