$\Large\text{Solution}$

考虑怎样判断一段内的数有没有在另一段内出现过。

这可以使用异或哈希解决：对每个位置 $i$ 上的数赋随机权值 $a_i$，微调后可以使得每一种颜色的所有权值异或起来为 $0$，那么一段区间 $\left[l,r\right]$ 内的颜色没有在另一段区间内出现过就等价于 $\oplus_{i=l}^{r}a_i=0$，容易发现**在 `long long` 范围内**取随机值时冲突概率很小，对权值数组求前缀和后将相同的位置放进同一个 `vector` 内，则 $ans=\sum \dfrac{s\times(s-1)}{2}$，其中 $s$ 为 `vector` 的大小。

再考虑第二问，我们在每个 `vector` 上跑一遍双指针即可。

时间复杂度 $\Theta(n)$。

**注意：请务必保证你的随机数是在 `long long` 范围内随机选取的，否则会得到 $70$ 分的好成绩。**

$\Large\text{Code}$

$\text{p.s.}$ 本题略卡空间。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,k,ansx=0x3f3f3f3f,tot,siz;
long long ans,a[1000005],tmp;
vector<int>v[1000005];
unordered_map<long long,int>mp;//使用 map<long long,vector<int>> 会爆空间
mt19937 rng(time(0));
uniform_int_distribution<long long>gen(1,0x3f3f3f3f3f3f3f3f);//随机数
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>k;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        v[a[i]].emplace_back(i);//将每一种颜色开一个 vector 存储
    }
    for(int i=1;i<=k;i++){
        tmp=0,siz=v[i].size();
        for(int j=0;j<=siz-2;j++)
            a[v[i][j]]=gen(rng),tmp^=a[v[i][j]];//随机赋权值
        a[v[i][siz-1]]=tmp;//保证同种颜色异或和为0
        v[i].clear();
    }
    for(int i=1;i<=n;i++){
        a[i]^=a[i-1];
        if(!mp.count(a[i]))
            mp[a[i]]=++tot;
        v[mp[a[i]]].emplace_back(i);
    }
    for(int i=1;i<=tot;i++){
        siz=v[i].size(),ans+=1ll*siz*(siz-1)/2;//统计个数
        for(int l=0,r=1;l<r&&r<siz;l++){//双指针，注意细节
            while(r<siz&&2*(v[i][r]-v[i][l])<=n)
                r++;
            if(l<r-1)
                ansx=min(ansx,n-2*(v[i][r-1]-v[i][l]));
            if(r<siz)
                ansx=min(ansx,2*(v[i][r]-v[i][l])-n);
        }
    }
    cout<<ans<<' '<<ansx;
    return 0;
}
```
