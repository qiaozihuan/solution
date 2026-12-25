### Solution

设最大数为 $k$。

注意到不是 $k$ 的数只有 $O(\sqrt n)$ 个，如果我们可以以 $O(\log n)$ 的代价找到一个不是 $k$ 的数并判断合法性，这做起来显然很有道理。

定义 $\text{solve}(L,R,val,cnt)$ 表示求解区间 $[L,R]$，$[L-1,N)$ 中有 $val$ 个数 $< k$，区间中的数有 $cnt$ 个 $< k$ 的情况。

考虑类似线段树的递归，我们询问 $mid$，则现在有两种情况：

1. $a_{mid}=k$，用问出来的信息递归到两侧。
2. $a_{mid}<k$，则 $mid \leftarrow mid-1$，这个操作总共只有 $O(\sqrt n)$ 次。

最后，初始的 $cnt$ 求法是随机找到第一个比这个数小的数数量 $> O(n^{\frac 1 4})$ 的数即可，这一段的上界显然也是 $O(\sqrt n)$。

总询问量 $O(\sqrt n \log n)$。

### Code

代码是 QOJ 的函数式交互格式。

```cpp
#include"prize.h"
#include<bits/stdc++.h>
#define cir(i,a,b) for(auto i=a;i<b;++i)
using namespace std;
unordered_map<int,vector<int>> asked;
auto check_ask(int p){
    if(asked.contains(p)) return asked[p];
    return asked[p]=ask(p);
}
mt19937 eng(251);
auto divide(int l,int r,int lr,int cnt,const int zcnt){
    if(l>r) return;
    const auto mid=(l+r)/2;
    const auto mcnt=check_ask(mid);
    const auto mcntl=mcnt[0],mcntr=mcnt[1];
    if(!(mcntl+mcntr)) throw mid;
    auto pl=mid;
    auto al=mcnt;
    auto bl=false,br=false;
    if(mcntl+mcntr!=zcnt){
        --cnt;
        if(!cnt) return;
        while(pl>l){
            --pl;
            const auto lcnt=check_ask(pl);
            al=lcnt;
            const auto lcntl=lcnt[0],lcntr=lcnt[1];
            if(!(lcntl+lcntr)) throw pl;
            if(!lcntl) bl=true;
            if(!lcntr) br=true;
            if(lcntl+lcntr==zcnt) break;
            --cnt;
            if(!cnt) return;
        }
        if(pl==l&&al[0]+al[1]!=zcnt) --pl;
    }
    if(!cnt) return;
    if(pl>l-1){
        const auto clcnt=lr-al[1];
        const auto crcnt=cnt-clcnt;
        if(eng()&1){
            if((!bl)&&clcnt) divide(l,pl,lr,clcnt,zcnt);
            if((!br)&&crcnt) divide(mid+1,r,al[1]-(mid-pl),crcnt,zcnt);
        }else{
            if((!br)&&crcnt) divide(mid+1,r,al[1]-(mid-pl),crcnt,zcnt);
            if((!bl)&&clcnt) divide(l,pl,lr,clcnt,zcnt);
        }
    }else if((!br)&&cnt){
        for(auto i=mid+1;i<r+1;++i){
            if(!cnt) break;
            const auto xcnt=check_ask(i);
            if(!(xcnt[0]+xcnt[1])) throw i;
            if(xcnt[0]+xcnt[1]==zcnt){
                divide(i+1,r,xcnt[0],cnt,zcnt);
                break;
            }
            --cnt;
        }
    }
}
int find_best(int n){
    asked.clear();
    auto zcnt=0;
    cir(i,0,min(n,500)){
        if(zcnt>44) break;
        const auto ucnt=check_ask(uniform_int_distribution<int>(0,n-1)(eng));
        zcnt=max(zcnt,ucnt[0]+ucnt[1]);
    }
    try{
        divide(0,n-1,zcnt,zcnt,zcnt);
        assert(false);
    }catch(const int&ans){
        return ans;
    }
}
```
