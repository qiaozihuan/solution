**题目大意** 

tetr 只有 I 块，没有旋、没有 hold，消行无 attack。

要求你打出无伤 all clear。

---
---

给一份效率喜人的做法。

**思路分析**

构造题重在一个方向。

首先如果任意 $a_i$ 之间相差 $k$ 的倍数，解法是显然的，竖着插到同一高度即可。

所以需要考虑的情况只在模 $k$ 意义下进行。故以下 $=$ 均为模 $k$ 意义下同余。

考虑平放块，当一个平放块覆盖 $[i,i+k)$ 时，这时其余行竖着插直到高过这个块，消掉的该行可以看做 $[i,i+k)$ 每列升高一格。

可以发现这个操作是很强的，相当于区间加的操作。

我们对原序列从左向右扫描，每次向 $i$ 加平放块（注意落点在 $[i,i+k)$ 最高的位置）执行区间加操作直到 $a_i=a_{i-1}$。

扫描一遍之后序列 $[1,n-k+1]$ 都相等，对于 $(n-k+1,n]$ 部分倒序再处理一遍即可。

操作上界一眼以为是 $n\cdot k\cdot (n-k)$ 的，实际上因为落点在 $[i,i+k)$ 的最高点，根本跑不满。

**Code**

```cpp
#include<bits/stdc++.h>
#define rep(i,a,b) for(int i=a;i<=b;i++)
#define dec(i,a,b) for(int i=a;i>=b;i--)
using namespace std;
int n,k,a[55];
vector<pair<int,int> > ans;
void Op(int x,int y){ans.push_back({x,y});}
void upd(int l,int r,int x){rep(i,l,r){while (a[i]<=x) Op(1,i),a[i]+=k;a[i]--;}}  //make a[l,r]>x
int main(){
    scanf("%d%d",&n,&k);
    rep(i,0,n-1) scanf("%d",a+i);
    rep(i,1,n-k){
        int mx=*max_element(a+i,a+i+k);
        while (a[i]%k!=a[i-1]%k) upd(0,i-1,mx),upd(i+k,n-1,mx),Op(2,i);
    }
    dec(i,n-k-1,0){
        int mx=*max_element(a+i,a+i+k);
        while (a[i+k]%k!=a[i+k-1]%k) upd(0,i-1,mx),upd(i+k,n-1,mx),Op(2,i);
    }
    rep(i,1,n-1) if(a[i]%k!=a[i-1]%k) return puts("-1"),0;
    rep(i,0,n-1) upd(i,i,*max_element(a,a+n));
    printf("%d\n",int(ans.size()));
    for(pair<int,int> v:ans) printf("%d %d\n",v.first,v.second+1);
    return 0;
}
```
