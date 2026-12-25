首先考虑答案可以为排列的情况。我们可以维护一个单调栈，钦定其中的元素单调递增。我们考虑已经处理完了 $1$ 到 $i-1$，并且算出了所有 $j\in[1,i-1]$，$j$ 左边第一个比它小的数的位置 $ls_j$。现在加入 $i$。我们现在可以弹出单调栈中的一些元素。由于一个元素被弹出时可以确定该元素右边第一个比它小的数的位置 $rs_i$，所以我们可以把所有能让 $rs_x=i$ 的元素 $x$ 弹出，也即 $(x-ls_x)\times(i-x)=b_x$ 的 $x$。操作完成后的栈顶即为 $ls_i$，最后加入 $i$ 即可。这样我们就可以求出所有元素的 $ls_i$ 和 $rs_i$。

如果答案不为排列，就有可能会出现弹栈弹到 $x$ 时 $a_i=a_x$ 的情况。其实 $rs_x$ 在 $ls_x$ 确定后也已经确定了，因为 $(x-ls_x)\times(rs_x-x)=b_x$。此时如果 $a_i=a_x$ ，则有 $ls_x=ls_i$ 且 $rs_x=rs_i$，所以我们直接判断一下 $(i-ls_x)\times(rs_x-i)=b_i$ 是否成立即可，成立则 $ls_i=ls_x$，否则 $ls_i=x$。

最后输出答案，直接输出 $n-(rs_i-ls_i-1)+1$ 即可。

代码：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e6+5;
int n,a[N],stk[N],top,la[N],ra[N];
signed main()
{
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++)
	{
		while(top)
		{
			int w=stk[top];
			if((w-la[w])*(i-w)==a[w]) ra[w]=i,top--;
			else if(a[i]%(i-la[w])==0&&a[w]/(w-la[w])==a[i]/(i-la[w])+(i-w)){la[i]=la[w];break;}
			else{la[i]=stk[top];break;}
		}
		stk[++top]=i;
	}
	while(top) ra[stk[top]]=n+1,top--;
	for(int i=1;i<=n;i++) cout<<n-(ra[i]-la[i]-1)+1<<" ";
	return 0;
}
```
