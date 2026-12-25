这题实际上区间 dp 就好了，不知道为什么有黑。

纪念独立做出来的第一道黑题。

首先，显然，$i! > \sum\limits_{j=1}^{i-1} j!$，所以每个元素一定会远离除了自己的最大值，所以除了最大值都远离最大值，最大值远离次大值，所以最大值一定会把其左边或右边的元素全部清掉才会被清除。

这里尝试给一个别的题解都感性证明的部分的严谨证明，如果次大值比最大值先被清，那么最大值会左右反复，导致其他元素被清的更多，但是由于左右最多保留一边，所以单边只有相对大小有关系，而留下的元素越多计时器越大，所以一定会使得一边比另一边都大，来让被清的元素达到最少。

有了这个理论，接下来直接区间 dp 就好了，我这里定义第一位是区间长度，第二维是区间左端点（相对大小有关，绝对大小无关，所以不用第三维剩余元素集合），细节有点多。

直接放代码吧，代码里有状态定义的更准确的注释，看注释就行，[AC 记录](https://www.luogu.com.cn/record/141932455)。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,f[109][109],g[109][109],m[109][109],q[109][109],a[109],r,w,o,z;//f[r][d]:[k,k+r-1]在[d,d+r-1]时最大的b,g[r][d]:最大值位置,m[r][d]:消除最大值后左端点的位置,q[r][d]:消除最大值后的区间长度
bool h[109][109];//h[r][d]:[次大值在最大值右边]
int main(){
    cin>>n;
    if(n==1) return cout<<"1",0;
    for(int i=1;i<=n;++i) f[1][i]=0,g[1][i]=i,h[1][i]=0,m[1][i]=0,q[1][i]=0;
    // for(int i=1;i<n;++i) g[2][i]=i,h[2][i]=1,i+(i+1)==n+1?(f[2][i]=i-1,m[1][i]=0,q[1][i]=0):i-1<n-(i+1)?(f[2][i]=i-1,m[2][i]=(i+1)+i-1,q[2][i]=1):(f[2][i]=n-(i+1),m[2][i]=i-(n-(i+1)),q[2][i]=1);
    for(int i=2;i<=n;++i){
        for(int u=1,v=i;v<=n;++u,++v) for(int s=u;s<v;++s){r=s-1,w=0;if(s+1+r-1<n) s+1+r>=n?(w=r-1+(s+1+r-1<n),o=z=0):(w=f[z=min(v+r,n-1)-(s+1+r)+1][o=s+1+r]+r);if(w>f[i][u]) f[i][u]=w,g[i][u]=s,m[i][u]=o,q[i][u]=z,h[i][u]=1;}//次大值在s右边
        for(int u=1,v=i;v<=n;++u,++v) if(n+1!=u+v&&h[i][n+1-v]){w=f[i][n+1-v];if(f[i][u]<w) f[i][u]=w,h[i][u]=0,g[i][u]=n+1-g[i][n+1-v],m[i][u]=n+1-(m[i][n+1-v]+q[i][n+1-v]-1),q[i][u]=q[i][n+1-v];}//次大值在s左边
    }
    a[1]=1,a[n]=2;
    int u=2,v=n-1,d=2,l=3,r=n;
    while(1){
        if(u>v) break;
        if(u==v){a[d]=l;break;}
        if(!f[v-u+1][u]){iota(a+d,a+d+v-u+1,l);break;}
        int t=g[v-u+1][u];
        bool s=h[v-u+1][u];
        o=m[v-u+1][u],z=q[v-u+1][u];
        if(s){
            for(int i=u;i<t;++i) a[i+d-u]=l++;
            for(int i=t+1+z;i<=v;++i) a[i+d-u]=l++;
            a[t+d-u]=r--;
            d=t+d-u+1,u=o,v=u+z-1;
        }
        else{
            for(int i=t+1;i<=v;++i) a[i+d-u]=l++;
            for(int i=u;i<=t-1-z;++i) a[i+d-u]=l++;
            a[t+d-u]=r--;
            u=o,v=u+z-1;
        }
    }
    for(int i=1;i<=n;++i) cout<<a[i]<<" ";
}
```
