## 题意

猫猫虫有 $x$ 的武力值，开局为 $0$，之后打比赛，每次打每次只打 $a_i$ 大于 $x$ 的比赛，然后 $x$ 变为 $\max(b_i,x)$。

## 思路

考虑贪心，让 $\max(a_i,b_i)$ 大于 $\max(a_{i-1},b_{i-1})$。

我们设两组数据，一组在前为 $a_i$ 和 $b_i$，一组在后 $a_j$ 和 $b_j$。$j$ 是 $i$ 后面一位。

- 当前一组的 $a$ 大于 $b$，后一组的 $a$ 大于 $b$。则若前一组可以完成，则后面那场肯定可以完成，因为完成前一场后能力要小于 $a_i$ 则一定小于 $a_j$，则一定可以打。

- 当前一组的 $a$ 小于 $b$，后一组的 $a$ 大于 $b$。则若前面可以完成，则 $x$ 变成 $b_i$，小于 $a_j$ 则后面肯定可以打。

- 当前一组的 $a$ 大于 $b$，后一组的 $a$ 小于 $b$。则若前面可以完成，则 $x$ 变成 $b_i$，若后一场不能打则 $x$ 变为 $b_i$，不然则为 $b_j$，若前面不打（本来可以打），则后面若可以打，则 $x$ 变为 $b_j$，但我们少打一场比赛，若不可以，则跳到其它的可能。

- 当前一组的 $a$ 大于 $b$，后一组的 $a$ 大于 $b$。则若前面可以完成，则 $x$ 变成 $b_i$，小于 $a_j$ 则后面肯定可以打。

我们希望每次跑完 $x$ 尽可能的小，这样肯定是最优的，所以之后就先排序 $a_i$，当 $a_i$ 也相等时，则排序 $b_i$。

## 如何统计结果

从小往大跑一遍，若可以比赛则比，并记录。

## 代码

```cpp
#include <bits/stdc++.h>
#define LL long long
using namespace std;
struct gg{LL a,b,max1;}g[1000005];
LL n,cc,ans;
bool cmp(gg a,gg b){
	if (a.max1!=b.max1) return a.max1<b.max1;
	if (a.a!=b.a) return a.a<b.a;
	return a.b<b.b;
}
signed main() {
    cin>>n;
    for (int i=1;i<=n;i++) cin>>g[i].a>>g[i].b,g[i].max1=max(g[i].a,g[i].b);
    sort(g+1,g+n+1,cmp);
    for (int i=1;i<=n;i++){
        if (cc<=g[i].a){
            ans++;
            cc=max(cc,g[i].b);
        }
    }
    cout<<ans;
    return 0;
}
```
