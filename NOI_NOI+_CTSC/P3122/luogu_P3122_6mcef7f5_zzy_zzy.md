### 前言
欸这不李超板子题吗，欸题解区咋全是凸包，复杂度还不够优秀欸。

### 解法
首先刚开始给的 $n$ 个点完全可以视为 $n$ 次一操作。对于每次询问，所有点在直线 $Ax+By=C$ 的一侧本质上就等价于 $Ax+By$ 的最小值都大于 $C$ 或者 $Ax+By$ 的最大值都小于 $C$，于是现在的问题就转换成了求 $Ax+By$ 的最值。这个式子无论插入和查询都是二元的，非常不好做。

套路地，由于 $A$ 与 $B$ 均为定值，考虑先对于 $Ax+By$ 除以一个 $B$ 再乘回来。除以完后就变成了要求 $\frac{A}{B}x+y$ 的最值，我们惊奇地发现，对于插入操作来讲，这个玩意是关于 $\frac{A}{B}$ 的一个一次函数！于是一个思路便很容易出来了：对于插入操作，我们向李超线段树中插入一条直线。对于查询操作，我们可以查询 $x=\frac{A}{B}$ 处的取值最值。这无疑是李超线段树的板子。

但是，我们考虑到每一次我们放在李超线段树中询问的横坐标是一个有理数，不一定是整数，且与一般情况不同地，这题我们是要比较它与一个整数 $C$ 的大小，这无疑会出线精度问题。于是我们写一个有理数类（不需要很复杂），并且将所有要查询的分数离线下来离散化。对于李超线段树，我们将其改为离散的，可以理解为把离散化后的值当作一些可能出现的横坐标，并对于它建一个李超线段树。

注意特判一些特殊情况。例如 $B=0$ 和离散化后的序列为空等。

时间复杂度 $O(n\log n)$，空间复杂度 $O(n)$，但是常数巨大，凸显不出它的优秀。

### 代码
```cpp
#include<bits/stdc++.h>
#define int __int128_t
using namespace std;
struct fra{
    int x,y;
};
fra mul(fra A,int k){
    return {A.x*k,A.y};
}
fra add(fra A,int k){
    return {A.x+A.y*k,A.y};
}
bool xiao(fra A,fra B){
    return (int)1*A.x*B.y<(int)1*B.x*A.y;
}
bool da(fra A,fra B){
    return (int)1*A.x*B.y>(int)1*B.x*A.y;
}
bool operator==(fra A,fra B){
    return ((int)1*A.x*B.y)==((int)1*B.x*A.y);
}
struct que{
    int opt,x,y,w;
}Q[200010];
fra lis[200010];
int len;
struct line{
    int k,b;
}lin[200010];
struct node{
    int ls,rs,id;
}tree[400010][2];
int Tot[2],CCnt=0;
fra js(int xian,fra AA){
    return add(mul(AA,lin[xian].k),lin[xian].b);
}
void insmin(int &p,int l,int r,int now){
    if(!p){
        p=++Tot[0];
        tree[p][0].id=now;
        return;
    }
    int mid=(l+r)>>1;
    if(xiao(js(now,lis[mid]),js(tree[p][0].id,lis[mid])))swap(now,tree[p][0].id);
    if(xiao(js(tree[p][0].id,lis[l]),js(now,lis[l]))&&xiao(js(tree[p][0].id,lis[r]),js(now,lis[r])))return;
    if(l==r)return;
    if(xiao(js(now,lis[l]),js(tree[p][0].id,lis[l]))){
        insmin(tree[p][0].ls,l,mid,now);
    }
    else insmin(tree[p][0].rs,mid+1,r,now);
}
void insmax(int &p,int l,int r,int now){
    if(!p){
        p=++Tot[1];
        tree[p][1].id=now;
        return;
    }
    int mid=(l+r)>>1;
    if(da(js(now,lis[mid]),js(tree[p][1].id,lis[mid])))swap(now,tree[p][1].id);
    if(da(js(tree[p][1].id,lis[l]),js(now,lis[l]))&&da(js(tree[p][1].id,lis[r]),js(now,lis[r])))return;
    if(l==r)return;
    if(da(js(now,lis[l]),js(tree[p][1].id,lis[l]))){
        insmax(tree[p][1].ls,l,mid,now);
    }
    else insmax(tree[p][1].rs,mid+1,r,now);
}
fra querymin(int p,int l,int r,fra now){
    if(!p)return (fra){(int)4e18,(int)1};
    if(l==r)return js(tree[p][0].id,now);
    int mid=(l+r)>>1;
    fra Ans=js(tree[p][0].id,now);
    if(xiao(lis[mid],now)){
        fra you=querymin(tree[p][0].rs,mid+1,r,now);
        if(xiao(you,Ans))Ans=you;
        return Ans;
    }
    fra zuo=querymin(tree[p][0].ls,l,mid,now);
    if(xiao(zuo,Ans))Ans=zuo;
    return Ans;
}
fra querymax(int p,int l,int r,fra now){
    if(!p)return (fra){-(int)4e18,(int)1};
    if(l==r)return js(tree[p][1].id,now);
    int mid=(l+r)>>1;
    fra Ans=js(tree[p][1].id,now);
    if(xiao(lis[mid],now)){
        fra you=querymax(tree[p][1].rs,mid+1,r,now);
        if(da(you,Ans))Ans=you;
        return Ans;
    }
    fra zuo=querymax(tree[p][1].ls,l,mid,now);
    if(da(zuo,Ans))Ans=zuo;
    return Ans;
}
inline int read(){
    int x=0,f=1;
    char ch=getchar();
    while(!isdigit(ch)){
        if(ch=='-')f=-1;
        ch=getchar();
    }
    while(isdigit(ch)){
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}

signed main(){
    int n=read(),q=read();
    int Cnt=0;
    for(int i=1;i<=n;i++){
        Q[i].opt=1;
        Q[i].x=read(),Q[i].y=read();
    }
    for(int i=n+1;i<=n+q;i++){
        Q[i].opt=read(),Q[i].x=read(),Q[i].y=read();
        if(Q[i].opt==2){
            Q[i].w=read();
            if(Q[i].y<0)Q[i].x=-Q[i].x,Q[i].y=-Q[i].y,Q[i].w=-Q[i].w;
            if(Q[i].y)lis[++Cnt]={Q[i].x,Q[i].y};
        }
    }
    sort(lis+1,lis+Cnt+1,xiao);
    len=unique(lis+1,lis+Cnt+1)-lis-1;
    int minn=4e18,maxn=-4e18,rt1=0,rt2=0;
    for(int i=1;i<=n+q;i++){
        if(Q[i].opt==1){
            lin[++CCnt]={Q[i].x,Q[i].y};
            minn=min(minn,Q[i].x);
            maxn=max(maxn,Q[i].x);
            if(len){
                insmin(rt1,1,len,CCnt);
                insmax(rt2,1,len,CCnt);
            }
        }
        else{
            if(!Q[i].y){
                int S1=minn*Q[i].x;
                int S2=maxn*Q[i].x;
                if(Q[i].x>0){
                    if(S1>Q[i].w||S2<Q[i].w){
                        cout<<"YES\n";
                    }
                    else cout<<"NO\n";
                }
                else{
                    if(S1<Q[i].w||S2>Q[i].w){
                        cout<<"YES\n";
                    }
                    else cout<<"NO\n";
                }
                continue;
            }
            fra Min=querymin(rt1,1,len,(fra){Q[i].x,Q[i].y});
            fra Max=querymax(rt2,1,len,(fra){Q[i].x,Q[i].y});
            if(da(mul(Min,Q[i].y),(fra){Q[i].w,(int)1})||xiao(mul(Max,Q[i].y),(fra){Q[i].w,(int)1})){
                cout<<"YES\n";
            }
            else cout<<"NO\n";
        }
    }
    return 0;
}
```
