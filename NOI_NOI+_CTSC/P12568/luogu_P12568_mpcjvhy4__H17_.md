## 前言

模拟赛 T1，超级困难 ad-hoc 构造，会不了一点。感觉不像蓝。

## 题目分析

容易发现一种选 $x$ 的策略：第 $i$ 次操作取 $x=(10^9+1)\times 2^i$，这样问题就变成了至少多少次操作使得任意两个相同的数受到操作的集合不同。

首先，第一个包不是送分的，不要傻乎乎以为是 $n-1$。考虑应该怎么设定包含关系最优，假设有一个扫描线扫过这一段，区间一定在 $l$ 被加入，$r+1$ 被删除。那么我们最多有 $2n$ 个可能变化的点，为了避免分类讨论，我们强制钦定 $1,n$ 两个位置也需要被区间包含。这样的话最后一个关键点 $n+1$ 就不能带来新段了，所以确定了一个上界 $2n-1$。如何构造？第 $i$ 个区间是 $[i,n+i-1]$ 即可。

也就是说我们可以用 $n$ 次操作划分出 $2n-1$ 个段。你可能有两个问题：一个是这个为啥这么构造第二个是为啥一定要划分成段不能剩着两个没被选的段并起来（就是那种操作了 $[2,3]$ 然后把 $1,4$ 拼接起来的这种）。答案都是下面的这个小证明：考虑两个互相被包含的段，$l_1<l_2\le r_2<r_1$，那换成 $[l_1,r_2],[l_2,r_1]$ 更优；如果两个段不交 $l_1\le r_1<l_2\le r_2$，那变成 $[l_1,l_2-1],[r_1+1,r_2]$ 更优。所以需要尽量让区间有交且不被包含。

然后考虑刚才忽略的东西：开头结尾。这个你可以枚举开头，双指针求结尾的位置，需要保证开头结尾没有重复数。然后就变成对子区间强制开头结尾选择的情况了。这个分段的段数可以倍增（也许有其他方法）预处理。

总体时间复杂度 $O(n\log n)$。

## 代码

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
using __gnu_pbds::gp_hash_table;
constexpr int N=2e5+2,B=18,Inf=0x3f3f3f3f;
int n,a[N],nxt[N][18],ans=Inf;
gp_hash_table<int,int>lstapp,cnt;
int query(int l,int r){
    int cur=l,cnt=0;
    for(int i=17;~i;i--)
        if(nxt[cur][i]<=r)
            cnt+=(1<<i),cur=nxt[cur][i];
    return(cnt+1)/2+1;
}
string program(){
	cin>>n;
	for(int i=1;i<=n;i++)
		cin>>a[i];
    nxt[n+1][0]=n+1;
    for(int i=n;i>=1;i--){
        nxt[i][0]=nxt[i+1][0];
        if(lstapp[a[i]])
            nxt[i][0]=min(nxt[i][0],lstapp[a[i]]);
        lstapp[a[i]]=i;
    }
    for(int j=1;j<=17;j++)
        for(int i=1;i<=n+1;i++)
            nxt[i][j]=nxt[nxt[i][j-1]][j-1];
    if(nxt[1][0]>n){
        print("0");
        return"H17";
    }
    for(int i=0,j=[&]()->int{
        int ret=n+1;
        for(int i=n;i>=1;i--)
            if(nxt[i][0]==n+1)
                ret=i;
        for(int i=ret;i<=n;i++)
            cnt[a[i]]++;
        return ret;
    }();i<nxt[1][0];i++){
        while(j<=n&&(i&&cnt[a[i]]))
            cnt[a[j++]]--;
        ans=min(ans,query(i+1,j-1));
    }
    print("{}",ans);
	return"H17";
}
string H17=program();
int main(){
    return 0;
}
```
