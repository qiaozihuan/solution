二十分钟想完，写代码磨蹭了 2 个小时，原因是感觉不好写，但实际上想清楚了是好写的。

### 题意：

对于一段区间，求出：$\sum^{i=r}_{i=l} \max(\min (H,\min(premax ,sufmax ))-h_i,0)$，注意这里的 $premax$ 和 $sufmax$ 是对于选中区间的。

### 思路：

首先我们发现题目中的 $premax$ 和 $sufmax$ 是有单调性的，考虑找出各自的贡献区间。具体来说，可以找到 $premax \leq sufmax$ 的最后一个位置。这样可以把式子拆成两个部分，以上可以通过二分 ST 表完成。

#### 考虑没有 $H$:

考虑左边，右边同理。此时我们对于每个值考虑贡献，发现一个值的贡献是一段区间，这个位置到下一个比它大的位置，之后比他大的位置又会产生贡献，于是我们从最左端一直往右找更大的然后计算答案，这个东西显然可以倍增来完成。

#### 考虑有 $H$：

考虑左边，右边同理。此时一样可以找到最后一个 $premax \leq H$ 的位置，对于位置前我们像之前一样操作，之后我们要求的是 $\sum^{i=r}_{i=l} \max(H-h_i,0)$，在线二维数点可以用主席树完成。

### 代码：

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define mk make_pair
#define int long long
using namespace std;
const int MAXN=5e5+10;
int h[MAXN],s[MAXN];
int jpl[MAXN][20],jpr[MAXN][20];
int wl[MAXN][20],wr[MAXN][20];
int st[MAXN][20],lg[MAXN],rt[MAXN];
int qmax(int l,int r){
    if(l>r) return 2e9;
    int len=lg[r-l+1];
    return max(st[l][len],st[r-(1<<len)+1][len]);
}
pii operator +(pii x,pii y){
    return mk(x.first+y.first,x.second+y.second);
}
struct SGT{
    int t[MAXN<<5],ls[MAXN<<5],rs[MAXN<<5],cnt,s[MAXN<<5];
    void upd(int &p,int vp,int l,int r,int x){
        p=++cnt;t[p]=t[vp]+x;ls[p]=ls[vp];rs[p]=rs[vp];s[p]=s[vp]+1;
        if(l==r) return ;int mid=l+r>>1;
        (x<=mid?upd(ls[p],ls[vp],l,mid,x):upd(rs[p],rs[vp],mid+1,r,x));
    }
    pii query(int p,int vp,int l,int r,int x,int y){
        if(x<=l&&r<=y) return mk(t[p]-t[vp],s[p]-s[vp]);
        int mid=l+r>>1;pii res=mk(0,0);
        if(x<=mid) res=res+query(ls[p],ls[vp],l,mid,x,y);
        if(y>mid) res=res+query(rs[p],rs[vp],mid+1,r,x,y);
        return res;
    }
}sgt;
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(NULL),cout.tie(NULL);
    int n,m,t;cin>>n>>m>>t;lg[0]=-1;stack<int>stk;
    for(int i=1;i<=n;i++) cin>>h[i],st[i][0]=h[i],lg[i]=lg[i>>1]+1,s[i]=s[i-1]+h[i];
    for(int i=1;i<=n;i++) wl[i][0]=i*h[i],wr[i][0]=(n-i+1)*h[i],jpr[i][0]=n+1;
    for(int i=1;i<=n;i++) sgt.upd(rt[i],rt[i-1],1,1e9,h[i]);
    for(int i=1;i<=n;i++){
        while(stk.size()&&h[stk.top()]<=h[i]) stk.pop();
        if(stk.size()) jpl[i][0]=stk.top(),wl[i][0]=(i-stk.top())*h[i];
        stk.push(i);
    }while(stk.size()) stk.pop();
    for(int i=n;i>=1;i--){
        while(stk.size()&&h[stk.top()]<=h[i]) stk.pop();
        if(stk.size()) jpr[i][0]=stk.top(),wr[i][0]=(stk.top()-i)*h[i];
        stk.push(i);
    }
    for(int j=1;j<=19;++j){
        for(int i=1;i<=n-(1<<j)+1;++i){
            st[i][j]=max(st[i][j-1],st[i+(1<<j-1)][j-1]);
        }
        for(int i=1;i<=n;i++){
            jpl[i][j]=jpl[jpl[i][j-1]][j-1],wl[i][j]=wl[i][j-1]+wl[jpl[i][j-1]][j-1];
            jpr[i][j]=jpr[jpr[i][j-1]][j-1],wr[i][j]=wr[i][j-1]+wr[jpr[i][j-1]][j-1];
        }
    }int ans=0,res=0;
    // for(int i=1;i<=n;i++) cout<<wl[i][0]<<" "<<wr[i][0]<<'\n';
    while(m--){
        int l,r,H;cin>>l>>r>>H;
        l^=(t*ans);r^=(t*ans);H^=(t*ans);
        int L=l,R=r,num=l-1;
        while(L<=R){
            int mid=L+R>>1;
            if(qmax(l,mid)<=qmax(mid+1,r)) L=mid+1,num=mid;
            else R=mid-1;
        }L=l,R=num;int l0=l-1;
        // cout<<num<<" ";
        while(L<=R){
            int mid=L+R>>1;
            if(qmax(l,mid)<=H) l0=mid,L=mid+1;
            else R=mid-1;
        }L=num+1,R=r;int r0=r+1;
        while(L<=R){
            int mid=L+R>>1;
            if(qmax(mid,R)<=H) r0=mid,R=mid-1;
            else L=mid+1;
        }ans=0;
        if(l<=l0){
            ans-=s[l0]-s[l-1];int now=l;
            for(int i=19;i>=0;i--){
                if(jpr[now][i]<=l0&&jpr[now][i]) ans+=wr[now][i],now=jpr[now][i]; 
            }ans+=h[now]*(l0-now+1);
        }
        if(r0<=r){
            ans-=s[r]-s[r0-1];int now=r;
            for(int i=19;i>=0;i--){
                if(jpl[now][i]>=r0) ans+=wl[now][i],now=jpl[now][i];
            }ans+=h[now]*(now-r0+1);
        }
        if(l0+1<=r0-1){
            pii w=sgt.query(rt[r0-1],rt[l0],1,1e9,1,H);
            ans+=H*w.second-w.first;
        }res^=ans;
    }cout<<res;
    return 0;
}
```
