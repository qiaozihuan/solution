思维挺简单的题，但代码有点恶心。

前两个操作就是线段树板子。我们考虑第三个操作如何实现。发现“接下来 $x$ 个操作”这个 $x$ 很难直接处理。我们想到将一次封锁操作拆解成封锁、撤销两次操作。这样是很好处理的。

接下来的思路就很自然，做题的话可以边写代码边想。 

我们设 $sum$ 为区间和，$add1$ 为加法懒标记，$add2$ 为乘法懒标记，$z$ 为区间被封锁数的个数，$add3$ 表示当前区间被封锁次数，$inrealsum$ 表示被封锁数的和。


```cpp
struct Segment_tree{
    LL sum,add1,add2,z,add3,inrealsum;
};
```

为了方便我们进行撤销操作，$add3$ 我们采取标记永久化的写法，因为我们封锁和撤销访问的节点是一模一样的，这样好写，也可以保证时间复杂度的正确性。一个细节点在于当一个节点的 $add3$ 被撤销到 $0$ 时，不能直接清空 $z$ 和 $inrealsum$，需要从子节点转移。

至于操作一和操作二只需要在打加法懒标记和乘法懒标记的时候把被封锁的区间去掉就可以了。

```cpp
#include<bits/stdc++.h>
#include<cstdio>
#define N 200200
#define LL long long  
#define mod 1000000007ll
inline int read(){
    int x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9')x=x*10+ch-'0',ch=getchar();
    return x*f;
}
using namespace std;
struct Segment_tree{
    LL sum,add1,add2,z,add3,inrealsum;
};
namespace segment_tree{
    Segment_tree a[N<<2];
    void pushup(int l,int r,int now){
        a[now].sum=(a[now<<1].sum+a[now<<1|1].sum)%mod;
        if(a[now].add3)a[now].z=r-l+1,a[now].inrealsum=a[now].sum;
        else a[now].z=a[now<<1].z+a[now<<1|1].z,a[now].inrealsum=(a[now<<1].inrealsum+a[now<<1|1].inrealsum)%mod;
    }
    void build(int l,int r,int now){
        a[now].add2=1;
        if(l==r){
            a[now].sum=read();
            return ;
        }
        int mid=l+r>>1;
        build(l,mid,now<<1);build(mid+1,r,now<<1|1);
        return pushup(l,r,now);
    }
    void add(int l,int r,int now,LL v){
        if(a[now].add3)return ;
        (a[now].add1+=v)%=mod;
        (a[now].sum+=(r-l+1-a[now].z)*v%mod)%=mod;
        return ;
    }
    void mult(int l,int r,int now,LL v){
        if(a[now].add3)return ;
        (a[now].add1*=v)%=mod;
        (a[now].add2*=v)%=mod;
        (a[now].sum+=(a[now].sum-a[now].inrealsum+mod)%mod*(v-1ll))%=mod;
        return ;
    }
    void Z(int l,int r,int now){
        a[now].add3++;
        a[now].z=r-l+1;
        a[now].inrealsum=a[now].sum;
        return ;
    }
    void remove_z(int l,int r,int now){
        a[now].add3--;
        if(!a[now].add3)a[now].z=0,a[now].inrealsum=0;
        if(l!=r&&!a[now].add3)a[now].z=a[now<<1].z+a[now<<1|1].z,a[now].inrealsum=(a[now<<1].inrealsum+a[now<<1|1].inrealsum)%mod;
        return ;
    }
    void pushdown(int l,int r,int now){
        int mid=l+r>>1;
        if(a[now].add2!=1){
            mult(l,mid,now<<1,a[now].add2);
            mult(mid+1,r,now<<1|1,a[now].add2);
            a[now].add2=1;
        }
        if(a[now].add1){
            add(l,mid,now<<1,a[now].add1);
            add(mid+1,r,now<<1|1,a[now].add1);
            a[now].add1=0;
        }
        return ;
    }
    void modify_add(int l,int r,int now,int x,int y,LL v){
        if(a[now].add3)return ;
        if(l>=x&&r<=y)return add(l,r,now,v);
        int mid=l+r>>1;
        pushdown(l,r,now);
        if(x<=mid)modify_add(l,mid,now<<1,x,y,v);
        if(y>mid)modify_add(mid+1,r,now<<1|1,x,y,v);
        return pushup(l,r,now);   
    }
    void modify_mult(int l,int r,int now,int x,int y,LL v){
        if(a[now].add3)return ;
        if(l>=x&&r<=y)return mult(l,r,now,v);
        int mid=l+r>>1;
        pushdown(l,r,now);
        if(x<=mid)modify_mult(l,mid,now<<1,x,y,v);
        if(y>mid)modify_mult(mid+1,r,now<<1|1,x,y,v);
        return pushup(l,r,now);
    }
    void modify_z(int l,int r,int now,int x,int y){
        if(l>=x&&r<=y)return Z(l,r,now);
        int mid=l+r>>1;
        pushdown(l,r,now);
        if(x<=mid)modify_z(l,mid,now<<1,x,y);
        if(y>mid)modify_z(mid+1,r,now<<1|1,x,y);
        return pushup(l,r,now);
    }
    void modify_remove_z(int l,int r,int now,int x,int y){
        if(l>=x&&r<=y)return remove_z(l,r,now);
        int mid=l+r>>1;
        pushdown(l,r,now);
        if(x<=mid)modify_remove_z(l,mid,now<<1,x,y);
        if(y>mid)modify_remove_z(mid+1,r,now<<1|1,x,y);
        return pushup(l,r,now);
    }
    LL query(int l,int r,int now,int x,int y){
        if(l>=x&&r<=y)return a[now].sum;
        int mid=l+r>>1;
        pushdown(l,r,now);
        LL ans=0;
        if(x<=mid)ans=query(l,mid,now<<1,x,y);
        if(y>mid)ans+=query(mid+1,r,now<<1|1,x,y);
        return ans%mod;
    }
}
int n,q;
vector<int>rmove[N][2];
int main(){
    n=read();q=read();
    segment_tree::build(1,n,1);
    for(int i=1;i<=q;i++){
        int opt=read();
        if(opt==1){
            int l=read(),r=read(),x=read();
            segment_tree::modify_add(1,n,1,l,r,x);
        }
        if(opt==2){
            int l=read(),r=read(),x=read();
            segment_tree::modify_mult(1,n,1,l,r,x);
        }
        if(opt==3){
            int l=read(),r=read(),x=read();
            segment_tree::modify_z(1,n,1,l,r);
            rmove[i+x][0].push_back(l);
            rmove[i+x][1].push_back(r);
        }
        if(opt==4){
            int l=read(),r=read();
            printf("%lld\n",segment_tree::query(1,n,1,l,r));
        }
        for(int j=0;j<rmove[i][0].size();j++)
            segment_tree::modify_remove_z(1,n,1,rmove[i][0][j],rmove[i][1][j]);
    }
    return 0;
}
```
题外话：很多人觉得这个题卡常事实上是复杂度错了，事实上这个题正常写法跑的还是很快的。如果你 TLE 了，请先分析一下自己代码时间复杂度。
