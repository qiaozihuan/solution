## Solution

代码这么短，思路这么难。

首先对于输入的排列 $p$，先让 $p:=b^{-1}\circ p$，转化为变成 $0,1,2\cdots n-1$ 的序列。

经过手玩，发现操作次数是 $n-排列的置换环个数$。道理如下：

一个排列，对两个在**相同**置换环的元素交换，会新增一个置换环，这两个元素到两个**不同**的置换环。

一个排列，对两个在**不同**置换环的元素交换，会新增一个置换环，这两个元素到两个**相同**的置换环。

考虑增量找 $b$，在 $j<i$ 的 $p_j$ 两两不在一个置换环里的时候，通过把 $p_i$ 和之前的元素交换，找它和哪个元素在一个置换环里，然后交换。最后形成了 $n$ 个置换环，就是答案。

加速：这个交换的元素只有一个，考虑批量对一个区间的元素循环移位，进行二分。

```
#include "library3.h"

#include <bits/stdc++.h>
using namespace std;
void solve(int n) {
    vector<int> b(n);
    for(int i=0;i<n;++i)b[i]=i;
    for(int i=1;i<n;++i){
        int now=query(b);
        auto check=[&](int mid)->bool{
            int tmp=b[i];
            b[i]=b[mid];
            for(int j=mid;j>=1;--j)b[j]=b[j-1];
            b[0]=tmp;
            int tt=query(b);
            for(int j=0;j<mid;++j)b[j]=b[j+1];
            b[mid]=b[i];b[i]=tmp;
            return tt<now+mid+1;
        };
        int l=0,r=i-1,ans=-1;
        while(l<=r){
            int mid=l+r>>1;
            if(check(mid))r=mid-1,ans=mid;
            else l=mid+1;
        }
        // printf("-- %d %d check(%d)=%d\n",i,ans,i-1,check(i-1));
        if(ans!=-1)swap(b[i],b[ans]);
    }
    answer(b);
}

```
