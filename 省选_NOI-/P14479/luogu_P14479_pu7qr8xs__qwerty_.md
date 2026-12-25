蒟蒻打比赛打一半被喊去体检，哭。

![](https://cdn.luogu.com.cn/upload/image_hosting/kfc2zl76.png)

## 题面分析
首先，对于一个长度为 $n$ 的序列，考虑**分割**的方式，那么有以下性质：

1. 分割点一定在前一半内（由右侧不短于左侧的题意得到）。

2. 其次，每一次分割贡献最多为 $1$。

3. 对于同一个左端点，右端点越靠右，答案单调不减。

因此，如果在 $[l,\frac{l+r}{2}]$ 里面可以找到使得后半段有贡献的分割点，则立刻分割。这是因为右侧贡献此刻不可能更大（最多为 $1$），且左侧留下的越长，答案越大。  
否则，直接返回 $0$（没有字符能够匹配，答案本身为 $0$，移动右端点也无益）。

## 复杂度分析

神秘数据。。。

这个做法在随机数据上优秀，但存在被极端数据卡掉的可能。

但是赛时数据强度过于迷惑。。。

##  代码

```cpp
#include<bits/stdc++.h>
#define N 1000007
using namespace std;
int n,q;
int a[N];
int chk(int l,int md){
    int r=(md<<1)-l+1;
    for(int i=l,j=md+1;j<=r;i++,j++)
        if(a[i]==a[j])
            return 1;
    return 0;
}
int f(int l,int r){
    if(l==r)
        return 0;
    int mid=(l+r)>>1;
    int k=(r+l-1)>>1;
    for(int i=k;i>=l;i--){
        int v=chk(l,i);
        if(v)
            return f(l,i)+v;
    }
    return 0;
}
int read(){
    int res=0;
    char c=getchar_unlocked();
    while(!isdigit(c))
        c=getchar_unlocked();
    while(isdigit(c)){
        res=(res<<3)+(res<<1)+(c^48);
        c=getchar_unlocked();
    }
    return res;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    n=read();
    q=read();
    for(int i=1;i<=n;i++)
        a[i]=read();
    for(int i=1;i<=q;i++){
        int l,r;
        l=read(),r=read();
        printf("%d\n",f(l,r));
    }
    return 0;
}
```
