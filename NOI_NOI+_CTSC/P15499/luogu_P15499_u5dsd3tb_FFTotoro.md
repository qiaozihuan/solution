询问的形式（类型询问和乘法询问）看起来有点奇怪，尝试先获得一些有用的信息。

玫瑰的总数量看起来是个不错的信息：如果确定了玫瑰的总数量 $c_r$，直接进行 $\texttt{answer}\ c_r$ 就是正确的！道理也很浅显，设前 $c_r$ 朵花中有 $x$ 朵玫瑰，那么 $l_{c_r}=c_r-x$ 且 $r_{c_r}=c_r-x$，即 $l_{c_r}=r_{c_r}$。

问题转换成了求解玫瑰的总数量。看到乘法操作，联想到解方程；但是随即可以发现，这是一个类似二元二次方程的形式，只用一次乘法操作没法确定任何信息。这启发我们使用多次乘法操作来获取信息，经过一些探索后可以发现，如果找到了两朵相邻的花 $p$ 和 $p+1$（下标从 $1$ 开始），使得 $p$ 是玫瑰且 $p+1$ 是百合，询问 $\texttt{multi}\ p-1$ 和 $\texttt{multi}\ p+1$ 分别可以得到 $l_p\times(r_p+1)$ 和 $(l_p+1)\times r_p$；记这两个值为 $x,y$，有 $c_r=p-x+y$。

现在只需要求出两朵相邻的玫瑰与百合。有一个小问题：可能原序列中并不存在这样的组合。为了避免这种情况，可以在序列最左边添加一朵假想的玫瑰，最右边添加一朵假想的百合，这样就至少存在一个满足条件的位置了。找到这个位置也很简单，使用二分，每次对于中点 $m$ 查询 $\texttt{type}\ m$，若为百合则递归左区间否则递归右区间；由于每次考虑的区间都满足最左边为玫瑰、最右边为百合，所以最终当 $l+1=r$ 时就得到了满足条件的位置。

此时只剩下了一个问题：如果找到的两朵花中，有一朵是假想出来的，该怎么处理？事实上这朵花并不会影响结果，考虑将所有不在合法范围内的 $\texttt{multi}$ 操作答案视为 $0$，经过检验可以简单地得出正确性。

分析操作次数：二分需要 $\lceil\log_2(n+1)\rceil\le 7$，接着需要最多 $2$ 次乘法操作。最多需要 $9$ 次操作，符合题意。

放代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
int main(){
  ios::sync_with_stdio(false);
  int t; cin>>t;
  while(t--){
    int n; cin>>n;
    auto type=[&](int x){
      cout<<"type "<<x<<endl;
      string s; cin>>s; return s[0];
    };
    auto multi=[&](int x){
      if(x<0||x>n)return 0;
      cout<<"multi "<<x<<endl;
      int s; cin>>s; return s;
    };
    int l=0,r=n;
    while(l<r){
      int m=l+r+1>>1;
      if(type(m)=='r')l=m;
      else r=m-1;
    } // 二分
    int w=l-multi(l-1)+multi(l+1);
    cout<<"answer "<<w<<endl;
  }
  return 0;
}
```
