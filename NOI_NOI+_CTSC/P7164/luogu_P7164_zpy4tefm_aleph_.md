一个比较神奇的做法。

### 题目大意

求 $\max\{(r-l+1)(\min_{k=l}^r a_k)(\min_{k=l}^r b_k)\}$。

### 思路

首先不难想到 $O(n^2)$ 的做法：枚举两个端点 $l$，$r$，ST表维护区间最小值即可。

考虑优化，设当前搜出的两个区间最小值的乘积为 $\text{prod}$，那么固定左端点，若想答案更优，区间长度至少是 $\lfloor\frac{\text{ans}}{\text{prod}}\rfloor$ 才行（因为固定左端点的话，右端点往右只会使区间最小值变小）。所以我们可以把右端点跳到 $\lfloor\frac{\text{ans}}{\text{prod}}\rfloor+l-1$ 的位置，继续搜就可以了。

再乱搞一下，随机左端点枚举顺序，轻松卡过。

### Code

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=200005;
int n,prod,a[N],b[N],lg[N],f1[N][25],f2[N][25];
void st(){
    for(int j=1;j<=20;j++){
        for(int i=1;i<=n;i++){
            if(i+(1<<(j-1))>n) break;
            f1[i][j]=min(f1[i][j-1],f1[i+(1<<(j-1))][j-1]);
            f2[i][j]=min(f2[i][j-1],f2[i+(1<<(j-1))][j-1]);
        }
    }
}
int query1(int l,int r){
    int k=lg[r-l+1];
    return min(f1[l][k],f1[r-(1ll<<k)+1][k]);
}
int query2(int l,int r){
    int k=lg[r-l+1];
    return min(f2[l][k],f2[r-(1ll<<k)+1][k]);
}
vector<int> tmp;
signed main(){
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    memset(f1,0x3f,sizeof(f1));
    memset(f2,0x3f,sizeof(f2));
    cin>>n;
    lg[0]=-1;
    for(int i=1;i<=n;i++){
        lg[i]=lg[i>>1]+1;
        cin>>a[i]>>b[i];
        f1[i][0]=a[i];
        f2[i][0]=b[i];
        tmp.push_back(i);
    }
    st();
    int ans=0;
    for(int l:tmp){
        for(int r=l;r<=n;r++){
            prod=query1(l,r)*query2(l,r);
            ans=max(ans,prod*(r-l+1));
            r=ans/prod+l-1;
        }
    }
    cout<<ans<<endl;
}
```
