好题，十分深刻了。

## 题意：

判断是否可以任意重排原序列使得序列变为差分单调不降的序列。

## 思路：

看到差分单调不降我们会联想到下凸壳，令人熟知的是凸壳会有一个最下方的点，这个点的左边斜率单调不升，右边斜率单调不降。

- 于是我们会有一个暴力的 $DP$，考虑设 $f_{i,j,p,q}$ 表示最底点左边的最前面两个元素的下标是 $i,j$，最低点右边的最后两个元素的下标是 $p,q$，是否可行。转移只需要枚举一下暴力转移即可，是 $O(N^4)$。
- 有一个比较明显的发现是，我们钦定加的点在左侧 (不是可以直接把序列翻转，是等价的。)，$j/p$ 两个下标其中之一必然是 $i-1$，于是我们可以把状态变为 $f_{i,0/1,j,k}$ 表示第最左边的下标是 $i$，$i-1$ 的下标在 $i$ 左边，还是在最右边。$j,k$ 是剩下两个位置顺次放是否可行。转移是简单的，枚举四种情况即可。
- 我们会发现上面的转移中如果我们固定了 $i,0/1,j$ 这几个维度，那么 $k$ 的取值一定是一段前缀，因为差分值更大更有利于转移，我们可以找到不能转移的分界点，于是我们考虑把维度中的一维拿出来，把可行性变为最优化。考虑设 $f_{i,j,k={0/1}}$ 表示最左边放 $i$，$i-1$ 放在左边第二个还是最右边，当 $k=0$ 时，$j$ 放在最右边，当 $k=1$ 时 $j$ 放在 $i$ 左边，右边的最小差分值，转移具体可以看代码，依旧是讨论四种情况。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=3e5+10;
const int N=5e3+10;
int a[MAXN],n;
int dp[N][N][2];
bool check(int x,int y,int z){
    return (a[z]-a[y]>=a[y]-a[x])||x==0;
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(NULL),cout.tie(NULL);
    int T;cin>>T;
    while(T--){
        cin>>n;
        for(int i=1;i<=n;i++) cin>>a[i];
        sort(a+1,a+1+n);
        //情况如下
        // i+1 i i-1 k j
        // i+1 i k j i-1
        // i+1 k j i-1 i
        // i+1 i-1 k j i
        for(int j=3;j<=n;j++) for(int k=0;k<=n;k++) dp[j][k][0]=dp[j][k][1]=2e9;
        dp[2][1][0]=0;dp[2][1][1]=a[2]-a[1];
        dp[2][0][0]=dp[2][0][1]=2e9;
        for(int i=2;i<n;i++){
            for(int j=0;j<i;j++){
                if(check(i-1,i,i+1)) dp[i+1][j][0]=min(dp[i+1][j][0],dp[i][j][0]);
                if(dp[i][j][0]<=a[i+1]-a[j]) dp[i+1][j][1]=min(dp[i+1][j][1],a[i]-a[i-1]);
                if(check(j,i,i+1)) dp[i+1][i-1][0]=min(dp[i+1][i-1][0],dp[i][j][1]);
                if(dp[i][j][1]<=a[i+1]-a[i-1]) dp[i+1][i-1][1]=min(dp[i+1][i-1][1],a[i]-a[j]);
            }
        }int fg=0;
        for(int i=0;i<n-1;i++) if(dp[n][i][0]<2e9||dp[n][i][1]<2e9) fg=1;
        if(fg) cout<<"YES"<<'\n';
        else cout<<"NO"<<'\n';
    }   
    return 0;
}
```

- 接下来考虑正解。有了上面的讨论，我们发现本质情况是不多的。有如下三种情况：

1. `i i-2 ... j i-1`
2. `i j ... i-2 i-1`
3. `i i-1 ... j`

- 对于前两种情况，我们可以设 $f_{i,0/1}$ 表示第一个位置填 $i$，最后一个位置填 $i-1$，$i-2$ 填在左 / 右边的 $j$ 的最小值。对于 $f_{i,0}$ 可以直接用 $f_{i-1,0/1}$ 转移因为发现此时依旧满足前两种情况。但对于 $f_{i,1}$ 右边的情况为第三种情况，与上面的不同。设 $g_{i,j}$ 表示三情况下最右边是 $j$ 的最小差值，此时 $j$ 需要满足的限制是 $a_i-a_j \ge g_{i-1,j}$，且满足 $j$ 最大，如果可以快速维护 $g$，那么我们可以使用线段树上二分找到这个位置。
- 对于第三种情况的转移我们考虑依旧讨论把 $i-2$ 加在哪一个位置，第一种加在左边此时只需要满足 $a_i \ge a_{i-1} \ge a_{i-2}$ 即可继承之前所有的值，第二种在前两种情况中加到左边，会对 $i-2$ 这个位置进行修改，讨论与之前类似，这些都可以用线段树轻松维护，于是做完了。复杂度 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MAXN=3e5+10;
const int inf=2e9;
const int N=5e3+10;
int a[MAXN],n;
int f[MAXN][2],g[MAXN][2];
bool check(int x,int y,int z){
    return (a[z]-a[y]>=a[y]-a[x])||x==0;
}
struct SGT{
    int t[MAXN<<2],tag[MAXN<<2],c[MAXN<<2];
    void build(int p,int l,int r){
        tag[p]=-1;c[p]=t[p]=2e9;
        if(l==r) return ;
        int mid=l+r>>1;
        build(p<<1,l,mid);build(p<<1|1,mid+1,r);
    }
    void push_down(int p,int l,int r){
        if(tag[p]==-1) return ;int mid=l+r>>1;
        t[p<<1]=tag[p];t[p<<1|1]=tag[p];
        c[p<<1]=tag[p]+a[l];c[p<<1|1]=tag[p]+a[mid+1];
        tag[p<<1]=tag[p];tag[p<<1|1]=tag[p];tag[p]=-1;
    }
    void push_up(int p){
        t[p]=min(t[p<<1],t[p<<1|1]);
        c[p]=min(c[p<<1],c[p<<1|1]);
    }
    void update(int p,int l,int r,int x,int y,int w){
        if(x<=l&&r<=y) return t[p]=w,tag[p]=w,c[p]=t[p]+a[l],void();
        int mid=l+r>>1;push_down(p,l,r);
        if(x<=mid) update(p<<1,l,mid,x,y,w);
        if(y>mid) update(p<<1|1,mid+1,r,x,y,w);
        push_up(p);
    }
    void upd(int p,int l,int r,int x,int w){
        if(l==r) return t[p]=min(t[p],w),c[p]=t[p]+a[l],void();
        int mid=l+r>>1;push_down(p,l,r);
        (x<=mid?upd(p<<1,l,mid,x,w):upd(p<<1|1,mid+1,r,x,w));
        push_up(p);
    }
    int find(int p,int l,int r,int w){
        if(l==r){
            if(c[p]>w) return -1;
            return l; 
        }int mid=l+r>>1;push_down(p,l,r);
        if(c[p<<1|1]<=w) return find(p<<1|1,mid+1,r,w);
        else return find(p<<1,l,mid,w);
    }
}sgt;
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(NULL),cout.tie(NULL);
    int T;cin>>T;
    while(T--){
        cin>>n;
        for(int i=1;i<=n;i++) cin>>a[i];
        sort(a+1,a+1+n);
        sgt.build(1,1,n);
        // f_0:i-2在左侧
        // f_1:i-2在右侧
        f[3][0]=a[2]-a[1];f[3][1]=a[3]-a[1];
        if(a[3]-a[2]>=a[2]-a[1]) sgt.upd(1,1,n,1,a[2]-a[1]);
        for(int i=4;i<=n;i++){
            f[i][0]=f[i][1]=2e9;
            if(f[i-1][0]<=a[i]-a[i-2]) f[i][0]=a[i-1]-a[i-3];
            if(check(i-3,i-2,i)) f[i][0]=min(f[i][0],f[i-1][1]);
            int s=sgt.find(1,1,n,a[i]);
            if(s!=-1) f[i][1]=a[i]-a[s];
            int sum=2e9;
            if(f[i-1][1]<=a[i]-a[i-1]) sum=a[i-2]-a[i-3];
            if(a[i]-a[i-1]>=a[i-1]-a[i-3]) sum=min(sum,f[i-1][0]);
            if(!check(i-2,i-1,i)) sgt.update(1,1,n,1,n,inf);
            sgt.upd(1,1,n,i-2,sum);
        }int ans=min({sgt.t[1],f[n][0],f[n][1]});
        if(ans<2e9) cout<<"YES"<<'\n';
        else cout<<"NO"<<'\n';
    }   
    return 0;
}
```
