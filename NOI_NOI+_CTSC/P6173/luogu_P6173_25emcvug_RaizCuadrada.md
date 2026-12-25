## 思路

在环上不好做，想到破环成链，那么就有一个 $O(n^4k)$ 的暴力做法：

设 $f_{i,j}$ 表示到第 $i$ 个位置，选了 $j$ 个门，且选第 $i$ 个位置的最小距离。

因为是顺时针，在序列上考虑倒序 dp。

则方程式为：

$$f_{i,j}=\min_{k=i+1}^{n+1}\{f_{k,j-1}+\sum_{l=i}^{k-1}r_l\times (l-i)\}$$

我们发现，最后的 $\sum_{l=i}^{k-1}r_l\times (l-i)$ 可以分解成 $\sum_{l=i}^{k-1}r_l\times l-i\times \sum_{l=i}^{k-1}r_l$，这有点像前缀和。

于是，设 $sum_i$ 和 $sumi_i$ 分别表示 $\sum_{j=1}^{i}r_j$ 和 $\sum_{j=1}^{i}r_j\times j$。

最终的方程式变为：

$$f_{i,j}=\min_{k=i+1}^{n+1}\{f_{l,j-1}+(sumi_{l-1}-sumi_{i})-i\times (sum_{l-1}-sum_{i})\}$$

这样，时间复杂度变为 $O(n^3k)$，可以得到 $80$ 分。

因为是倒序，我们设 $p$ 和 $q$ 满足 $p>q$ 且 $q$ 优于 $q$，则有以下不等式：

$$f_{p,j-1}+(sumi_{p-1}-sumi_{i})-i\times (sum_{p-1}-sum_{i})<f_{q,j-1}+(sumi_{q-1}-sumi_{i})-i\times (sum_{q-1}-sum_{i})$$

$$\frac{f_{p,j-1}-f_{q,j-1}+sumi_{p-1}-sumi_{q-1}}{sum_{p-1}-sum_{q-1}}<i$$

斜率优化的标准形式。

时间复杂度降为 $O(n^2k)$，可以通过此题。

## 代码

```cpp
inline double slope(int i,int j,int p){
    return (f[i][p]-f[j][p]+sumi[i-1]-sumi[j-1])*1.0/(sum[i-1]-sum[j-1]);
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>k;
    for(int i=1;i<=n;i++)cin>>r[i];
    for(int i=1;i<=n;i++)r[i+n]=r[i];
    for(int i=1;i<=2*n;i++){
        sum[i]=sum[i-1]+r[i];
        sumi[i]=sumi[i-1]+r[i]*i;
    }
    for(int p=1;p<=n;p++){
        for (int i=0;i<=2*n;i++)
            for (int j=0;j<=k;j++)
                f[i][j]=1e18;
        for(int i=0;i<=k;i++)f[p+n][i]=0;
        for(int j=1;j<=k;j++){
            int h=0,t=0;
            q[t++]=p+n;
            for(int i=p+n-1;i>=p;i--){
                while(h+1<t&&slope(q[h],q[h+1],j-1)>=i)h++;
                f[i][j]=f[q[h]][j-1]+(sumi[q[h]-1]-sumi[i])-i*(sum[q[h]-1]-sum[i]);
                while(h+1<t&&slope(q[t-2],q[t-1],j-1)<=slope(q[t-1],i,j-1))t--;
                q[t++]=i;
            }
        }
        ans=min(ans,f[p][k]);
    }
    cout<<ans<<"\n";
    return 0;
}
```

完结撒花。
