# 后缀排序

### 即对字符串 $S$ 的所有后缀根据字典序排序。

## 实现：

### 算法1：暴力排序

直接进行 $O(n)$ 比较，时间复杂度 $O(n^2 \log n)$。

### 算法2：倍增优化

我们考虑长为 $2^k$ 的串的比较，该串可以分为前后均长 $2^{k-1}$ 的串，那么只要知道这两个串的排名，就可以对所有 $2^k$ 的串进行双关键字排序。

于是每次记录 $rk_i$ 为 $S[i\sim i+2^k-1]$ 的排名，则 $S[i\sim i+2^k-1]$ 的两个关键字为 $(rk[i],rk[i+2^k])$，倍增处理 $2^k$，每次排序即可。

当某后缀无法拓展至 $2^k$ 时，由于越界访问 $sa[]$，$sa[]$ 值为 $0$，则该关键字无限小，正好对应了字典序排序中“空字符字典序无限小”，因此可以不用特判，开两倍空间即可。

时间复杂度 $O(n\log^2n)$。

### 算法3：基数排序优化

因为当 $n=10^6$ 时，$n\log^2n$ 接近 $4 \times 10^8$，$2s$ 的时限明显过不了，考虑继续优化。

尝试优化时，我们发现双关键字排序复杂度为 $O(n\log n)$，尝试从这里着手优化。

于是想到了基数排序——时间复杂度 $O(n|P|)$，$|P|$ 为数的位数，这里为 $2$，于是排序复杂度变为 $O(n)$。

时间复杂度 $O(n\log n)$。

### 算法4：[最优原地后缀排序算法](https://oi-wiki.org/string/sa-optimal-inplace/)，详解 $oi-wiki$（~在这里不赘述其实是因为笔者也没有很好地理解其中的原理~）

### 最终代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+10;
const int INF=0x3f3f3f3f;
char s[N];
int sa[N],t[N],t2[N],c[N],n;
void build_sa(int m){
    int *x=t,*y=t2;
    for(int i=0;i<m;i++){
        c[i]=0;
    }
    for(int i=0;i<n;i++){
        c[x[i]=s[i]]++;
    }
    for(int i=1;i<m;i++){
        c[i]+=c[i-1];
    }
    for(int i=n-1;i>=0;i--){
        sa[--c[x[i]]]=i;
    }
    for(int k=1;k<=n;k<<=1){
        int p=0;
        for(int i=n-k;i<n;i++){
            y[p++]=i;
        }
        for(int i=0;i<n;i++){
            if(sa[i]>=k){
                y[p++]=sa[i]-k;
            }
        }
        for(int i=0;i<m;i++){
            c[i]=0;
        }
        for(int i=0;i<n;i++){
            c[x[y[i]]]++;
        }
        for(int i=1;i<m;i++){
            c[i]+=c[i-1];
        }
        for(int i=n-1;i>=0;i--){
            sa[--c[x[y[i]]]]=y[i];
        }
        swap(x,y);
        p=1;
        x[sa[0]]=0;
        for(int i=1;i<n;i++){
            x[sa[i]]=(y[sa[i-1]]==y[sa[i]]&&y[sa[i-1]+k]==y[sa[i]+k]?p-1:p++);
        }
        if(p>=n){
            break;
        }
        m=p;
    }
}
signed main() {
    cin>>s; 
    n=strlen(s);
    build_sa(123);
    cout<<sa[0]+1;
    for(int i=1;i<n;i++){
        cout<<" "<<sa[i]+1;
    }
    cout<<endl;
    return 0;
}
```
