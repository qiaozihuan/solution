[Link](https://www.luogu.com.cn/problem/P4684)

这个题关键在于如何不重不漏地计数。

首先注意到，我们不需要考虑一条鱼在吃掉别的鱼之后又被吃掉的。因为我们只关心最终那条鱼体内的宝石，所以直接让它一个个吃过来就可以了。

把所有鱼按照长度从小到大排序。选定最终抓到的鱼为 $i$，则它体内的宝石（除自身外）是一段前缀的子集。容易求出对每个 $i$ 可选的前缀 $[1,f_i]$。

为了避免重复，一方面，对每种宝石的鱼，我们只考虑抓到其中长度最长的那个。显然抓住长度较短的情形完全被包含。另一方面，对两种不同宝石的鱼，设鱼 $i,j(i \le j)$ 体内的宝石分别为 A,B。此时当然有 $f_i \le f_j$。那么，如果没有在 $[1,f_i]$ 取所有的 A，又取了至少一个 B，这种情况就被包含在抓住 $j$ 的情况里了。固定 $i$，对所有的 $j$ 都要满足上述条件，所以可行的情况就有两种：

- 取了所有的 A。此时还不能保证不重复，因为 $[1,f_j]$ 中 A 的个数可能严格大于 $[1,f_i]$。注意到 $f$ 单调不减，所以可以二分出第一个满足上述严格大于的位置，这个位置之后的宝石都不能取。
- 没有取 B。即 $i$ 之后的所有宝石都不取。

一个可重集的子集数目是它所有元素出现次数加一的乘积。上面两条限制都是针对某些元素的取的次数的，所以直接在乘法中修改对应的项即可。

具体实现时，我们不难维护出一段前缀的各种宝石出现次数。一个小技巧是将宝石重新编号，按照最后一次出现位置排序。这样两种情形都可以化为一段区间的乘积，在线段树上修改查询即可。

被卡了一点空间。

Code：

```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#include<algorithm>
#include<set>
using namespace std;
const int N=5e5+5;
int n,k,t,P,f[N],cnt[N],ans;set<int> S[N];
struct node{int l,c;}a[N];
bool operator <(const node&a,const node&b){return a.l<b.l;}
#define ls p<<1
#define rs p<<1|1
#define mid ((l+r)>>1)
int val[N<<2];
void build(int p,int l,int r){
    if(l==r){val[p]=cnt[l]%P;return;}
    build(ls,l,mid);build(rs,mid+1,r);
    val[p]=val[ls]*val[rs]%P;
}
void modify(int p,int l,int r,int x,int v){
    if(l==r){val[p]=v%P;return;}
    if(x<=mid)modify(ls,l,mid,x,v);
    else modify(rs,mid+1,r,x,v);
    val[p]=val[ls]*val[rs]%P;
}
int query(int p,int l,int r,int L,int R){
    if(l>=L&&r<=R)return val[p];
    if(R<=mid)return query(ls,l,mid,L,R);
    if(L>mid)return query(rs,mid+1,r,L,R);
    return query(ls,l,mid,L,R)*query(rs,mid+1,r,L,R)%P;
}
#undef ls
#undef rs
#undef mid
int main(){
    // freopen("fish.in","r",stdin);
    // freopen("fish.out","w",stdout);
    scanf("%d%d%d",&n,&k,&P);
    for(int i=1;i<=n;i++)scanf("%d%d",&a[i].l,&a[i].c);
    sort(a+1,a+n+1);t=k;
    for(int i=n;i>=1;i--){if(!cnt[a[i].c])cnt[a[i].c]=t--;a[i].c=cnt[a[i].c];}
    memset(cnt,0,sizeof(cnt));
    for(int i=1;i<=n;i++)cnt[a[i].c]++,S[a[i].c].insert(i);
    for(int i=1;i<=k;i++)cnt[i]++;build(1,1,k);
    // for(int i=1;i<=n;i++)printf("  %d %d\n",a[i].l,a[i].c);
    for(int i=n,p=n,c;i>=1;i--)
        if(*--S[c=a[i].c].end()==i){
            while(p&&a[p].l*2>a[i].l){
                int x=a[p].c;--cnt[x];
                modify(1,1,k,x,cnt[x]);--p;
            }f[c]=p;
            int x=*S[c].upper_bound(f[c]),L=c,R=k,pos=k;
            while(L<=R){
                int mid=L+R>>1;
                if(f[mid]<x)pos=mid,L=mid+1;
                else R=mid-1;
            }
            // printf("%d %d %d %d %d\n",c,pos,cnt[1],cnt[2],cnt[3]);
            ans=(ans+(c==1?1:query(1,1,k,1,c-1))*
                (((c==pos?1:query(1,1,k,c+1,pos))+(cnt[c]-1))%P)%P)%P;
        }
    printf("%d\n",ans);
    return 0;
}
```
