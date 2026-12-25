提供一个主席树做法。
# 题意
题目清晰，不再赘述。

# 做法
这题要求不可以全部取 $k$ 种颜色的宝石，朴素想法可能是直接枚举哪种不选，但是枚举时间复杂度过高，无法承受。

这题比较显然需要求某一面积内宝石数量，需要用到扫描线，这里用主席树来实现。那如何方便的使用主席树？

这题是用一个横的线去扫描下方的宝石，启示我们可以考虑枚举纵轴，将横坐标离散化，将其视作主席树下标，存入主席树中。

将宝石按纵坐标从小到大排序，从下方向上方枚举，你会发现在当前点时计算当前点的贡献其实并不好算，但是可以发现：
```
     *
  *
        *
*
```
假设当前枚举到从下往上第四个点，它的加入会怎么样影响答案？

原本横坐标离它最近的 3 号点和 2 号点之间有一个向上和向下无限延伸的矩形（下方已知肯定没有点，上方还不一定，不可以直接算贡献），现在已知上面有点了，此时就可以结算前面的点的贡献了。

这样处理了每种颜色向下的贡献，但是这些都是考虑有上边界的矩形的贡献，前面说的延迟算贡献没有考虑同种颜色间上下无限延伸矩形贡献，补上即可。

详解代码实现：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define DF(i,a,b) for(int i=(a);i>=(b);i--)
#define pt array<int,3>
const int N=2e5+10,inf=1e18;
int T,n,k,X[N],Y[N],id=0,rt[N];
struct node{int x,y,c;}a[N];
bool cmpy(const node&x,const node&y){return x.y<y.y;}
set<int>pos[N];
bool cmp(const pt&x,const pt&y){return x[1]<y[1];}
struct nd{int l,r,v;}t[N<<5];
void build(int&p,int l,int r){
    p=++id;
    if(l==r)return;
    int mid=(l+r)>>1;
    build(t[p].l,l,mid);build(t[p].r,mid+1,r);
}
void update(int&p,int ls,int l,int r,int pos,int k){
    p=++id;t[p]=t[ls],t[p].v+=k;
    if(l==r)return;
    int mid=(l+r)>>1;
    if(pos<=mid)update(t[p].l,t[ls].l,l,mid,pos,k);
    else update(t[p].r,t[ls].r,mid+1,r,pos,k);
}
int query(int x,int y,int l,int r,int ql,int qr){
    if(ql>r||qr<l)return 0;
    if(ql<=l&&r<=qr)return t[y].v-t[x].v;
    int mid=(l+r)>>1,res=0;
    if(ql<=mid)res+=query(t[x].l,t[y].l,l,mid,ql,qr);
    if(qr>mid)res+=query(t[x].r,t[y].r,mid+1,r,ql,qr);
    return res;
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>T;
    while(T--){
        int ans=0;id=0;
        cin>>n>>k;
        F(i,1,k)pos[i].clear();
        F(i,1,n){
            int c;cin>>X[i]>>Y[i]>>c;
            a[i]={X[i],Y[i],c};
        }
        sort(X+1,X+n+1);
        int cnt=unique(X+1,X+n+1)-X-1;
        F(i,1,n)a[i].x=lower_bound(X+1,X+cnt+1,a[i].x)-X;
        sort(a+1,a+n+1,cmpy);
        build(rt[0],1,cnt);
        F(i,1,n)update(rt[i],rt[i-1],1,cnt,a[i].x,1);
        for(int i=1,j;i<=n;i=j){
            j=i+1;
            while(j<=n&&a[j].y==a[i].y)j++;
            F(p,i,j-1){
                int x=a[p].x,c=a[p].c;
                auto it=pos[c].lower_bound(x);
                if(it!=pos[c].end()&&*it==x)continue;
                int L=(it==pos[c].begin())?0:*prev(it),R=((it==pos[c].end()))?cnt+1:*it;
                ans=max(ans,query(rt[0],rt[i-1],1,cnt,L+1,R-1));
            }
            F(p,i,j-1)pos[a[p].c].insert(a[p].x);
        }
        F(c,1,k){
            int L=0;
            for(auto it=pos[c].begin();it!=pos[c].end();it++){
                int R=*it;
                ans=max(ans,query(rt[0],rt[n],1,cnt,L+1,R-1)),L=R;
            }
            ans=max(ans,query(rt[0],rt[n],1,cnt,L+1,cnt));
        }
        cout<<ans<<"\n";
    }
    return 0;
}
```
