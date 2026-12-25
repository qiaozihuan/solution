### 大体思路：
本题是两道模板题的拼好题。

我们看题目要求，可以想到，既然最后是要按位或上 $k$ 的，则 $a_i$ 中部分位是完全不用的，我们可以将 $a_i$ 或上 $k$，再减去 $k$，消除这些位的影响。

接着观察题目，要选定若干个数，让它们的异或值最大，这个不难想到线性基。（毕竟模板就是这样的）

但是本题涉及的区间有点多，我们要维护区间，如果不这样，即使线性基很快，也会超时。维护区间，我们考虑 ST 表或线段树，这里我是用线段树的（~~因为我写不来 ST 表~~）。线段树的每一个节点维护一个区间的线性基，叶子节点就是直接一个数，再往上就是子节点合并线性基。

查询就是一个线性基遍历节点插入元素。

本题只有建树和查询，没有修改，还是比较好做的。

### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
long long T,n,q,k,a[10005],l,r,kk,c[36],ss[36],ans,pp[36];
struct node{
    long long p[36];
}w[400005];
void build(int l,int r,int x){
    if(l==r){
        for(int bit=32;bit>=0;bit--) {
            if((a[l]&c[bit])==0)continue;
            w[x].p[bit]=a[l];
            break;
        }
        return;
    }
    build(l,(l+r)/2,x*2);
    build((l+r)/2+1,r,x*2+1);
    for(int i=0;i<=32;i++){
        w[x].p[i]=w[x*2].p[i];
        ss[i]=w[x*2+1].p[i];
    }
    for(int i=0;i<=32;i++){
        for(int bit=32;bit>=0;bit--) {
            if((ss[i]&c[bit])==0)continue;
            if(w[x].p[bit]==0){
                w[x].p[bit]=ss[i];
                break;
            }
            else{
                ss[i]^=w[x].p[bit];
                if(ss[i]==0)break;
            }
        }
    }
}
bool inrang(int l,int r,int L,int R){
    if(L>=l&&R<=r)return 1;
    else return 0;
}
bool outrang(int l,int r,int L,int R){
    if(R<l||L>r)return 1;
    else return 0;
}
void query(int l,int r,int L,int R,int x){
    if(inrang(l,r,L,R)){
        for(int i=0;i<=32;i++){
            ss[i]=w[x].p[i];
        }
        for(int i=0;i<=32;i++){
            for(int bit=32;bit>=0;bit--) {
                if((ss[i]&c[bit])==0)continue;
                if(pp[bit]==0){
                    pp[bit]=ss[i];
                    break;
                }
                else{
                    ss[i]^=pp[bit];
                    if(ss[i]==0)break;
                }
            }
        }
        return;
    }
    if(outrang(l,r,L,R)){
        return;
    }
    query(l,r,L,(L+R)/2,x*2);
    query(l,r,(L+R)/2+1,R,x*2+1);
}
int main(){
    scanf("%lld",&T);
    c[0]=1;
    for(int i=1;i<=32;i++){
        c[i]=c[i-1]*2;
    }
    while(T--){
        memset(w,0,sizeof(w));
        scanf("%lld%lld%lld",&n,&q,&k);
        for(int i=1;i<=n;i++){
            scanf("%lld",&a[i]);
            a[i]|=k;
            a[i]-=k;
        }
        build(1,n,1);
        for(int i=1;i<=q;i++){
            scanf("%lld%lld",&l,&r);
            query(l,r,1,n,1);
            ans=0;
            for(int i=32;i>=0;i--){
                kk=ans^pp[i];
                if(kk>ans)ans=kk;
            }
            ans|=k;
            printf("%lld\n",ans);
            memset(pp,0,sizeof(pp));
        }
    }
    return 0;
}
```
