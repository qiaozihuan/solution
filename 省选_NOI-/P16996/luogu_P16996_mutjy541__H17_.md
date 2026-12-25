## 前言

一开始看错题，以为是对于每个 $i(i\ne n)$ 出错一次，想了半天。如果有会做的可以联系我。

## 题目分析

考虑冒泡排序干了什么。这个排序其实就是好每次确定当前未确定的最后一位（以下我称之为“落位”）。从此之后这一位就会锁定，不会再改变。

先考虑最终排出来并不正确的情况。因为一共只有一次错的机会，你考虑枚举这次机会用在了落位哪个数的时候。假设当前需要让 $i$ 落位，我们需要选一个 $j\in[1,i-1]$ 来顶替 $i$。这个错误的比较可以应用于两个场景：1. 让 $j$ 跳过一个比 $j$ 大的数；2. 让 $j$ 意外被选中。

我们先考虑前者，这要求落位完 $i+1$ 之后 $j$ 是前缀最大值，而且后面恰好有一个数比 $j$ 大，因此 $j=i-1$。你考虑如何满足经过 $n-i$ 次落位前面都比它小，每次落位对单个数来说就是把前面最大的那个数移动到它后面。因此你需要保证 $i-1$ 之前比它大的数有不超过 $n-i$ 个。

接下来考虑后者，这要求 $j$ 是后缀最大值（不包括锁定位），而且不是前缀最大值（这个条件也就是 $j\ne i$）。考虑如何满足后缀最大值，超过 $j$ 的数而且在 $j$ 之前的数中，显然后面不能存在 $[j+1,i]$，那么说明 $[j+1,i]$ 在前面，而且不能被移动到后面。不能移动到后面意味着有 $n-i$ 个更大的数被移动走了，这些数肯定就是 $[i+1,n]$。综上的话要求是 $[j+1,n]$ 必须在 $j$ 之前并且 $j<i$。

显然这两者没有交集因为 $j=i-1$ 的时候两者矛盾。这两部分都只需要求 $i$ 之前比 $i$ 大的数的个数。这个可以直接树状数组。

然后就考虑能不能将错就错，排出正确的顺序。显然只要这个错误不影响落位就可以。那也就是只要存在一次比较的两个数都不是落位的数就可以。第一次需要满足 $n$ 是第一个或者第二个；下一次需要满足排列剔除 $n$ 之后，$n-1$ 是第一个或者第二个……这个也可以根据 $i$ 之前比 $i$ 大的数个数推出来。

时间复杂度 $O(n\log n)$，瓶颈在求逆序对（树状数组求比 $i$ 大的数量）。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=2e6+1;
int n,a[N],tr[N],cnt[N],sum[N],ans;
void add(int x){
    #define lowbit(x) ((x)&(-(x)))
    for(;x<=n;x+=lowbit(x))
        tr[x]++;
    return;
    #undef lowbit
}
int qry(int x){
    #define lowbit(x) ((x)&(-(x)))
    int ret=0;
    for(;x;x-=lowbit(x))
        ret+=tr[x];
    return ret;
    #undef lowbit
}
int query(int l,int r){
    if(l>r)
        return 0;
    return qry(r)-qry(l-1);
}
string program(){
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        add(a[i]),cnt[a[i]]=query(a[i]+1,n),sum[a[i]]=(cnt[a[i]]==n-a[i]);
    }
    for(int i=1;i<=n;i++)
        sum[i]+=sum[i-1];
    for(int i=n;i>1;i--){
        if(cnt[i-1]<=n-i)
            ans++;
        ans+=sum[i-1];
    }
    for(int i=1;i<=n;i++){
        if(a[i]==1)
            continue;
        if(i-1-cnt[a[i]]>1){
            ans++;
            break;
        }
    }
    print("{}",ans);
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
