神秘脑电波题。

为了方便，我们先将 Bajtyna 称为 A，Bitek 称为 B。

首先看子任务 3，这是唯一对正解有启发的子任务。

当 $a_i=b_i$ 时，显然 A 的视角和 B 的视角是完全一样的，只用考虑一个人的视角。

那么考虑构造一组答案，由于我们要减去最小的值，所以先将 $a_i$ 从大到小排序，这样最后一个位置就一定是最小值了。

考虑从大到小分配每个数到集合 $A$ 或 $B$，定义 $f(S)$ 为集合 $S$ 中每个数的大小之和，$g(S)$ 为集合 $S$ 中最小的数，当前考虑到第 $i$ 个数，不妨设 $f(A)\leq f(B)$ 且满足：

$$f(A)\geq f(B)-g(B)\\f(B)\geq f(A)-g(A)$$

那么为了让两个集合仍然满足上面的式子，我们只能将 $a_i$ 给 $A$，然后发现当将 $a_i$ 加入 $A$ 后：

第一条式子变为 $f(A)+a_i\geq f(B)-g(B)$，显然成立。

第二条式子因为 $a_i=g(A)$，所以变为 $f(B)\geq f(A)$，也成立。

所以这样一定能构造出两个集合 $A,B$，且**交换后也合法**。

然后考虑正解。注意到由于两个集合可以交换，那么**一定能在另一个人的视角将较大的那个集合分配给他**。

具体来说，先按 $a_i$ 从大到小排序，在 A 的视角下构造出集合 $A,B$，那么 A 可以拿**任意一个集合**。所以只要将在 B 视角下较大的那个集合分给 $B$ 就行了。

时间复杂度瓶颈在排序，$O(n\log_2n)$。

:::success[$\texttt{code}$]
```cpp
#pragma GCC optimize("Ofast","inline")
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll N=5e5+10,INF=0x3f3f3f3f3f3f3f3f;
ll a[N],b[N],c[N];
bool ans[N];
ll n;
bool cmp(ll x,ll y){return a[x]>a[y];}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) cin>>b[i];
	for(int i=1;i<=n;i++) c[i]=i;
	sort(c+1,c+1+n,cmp);
	ll aa=0,ab=0,ba=0,bb=0; bool re=0;
	for(int i=1;i<=n;i++)
		if(aa<ab) aa+=a[c[i]],bb+=b[c[i]];
		else ab+=a[c[i]],ba+=b[c[i]],ans[c[i]]=1;
	if(ba<bb) re=1;
	for(int i=1;i<=n;i++) cout<<(ans[i]^re)<<" ";
	return 0;
}
```
:::

~代码真短~
