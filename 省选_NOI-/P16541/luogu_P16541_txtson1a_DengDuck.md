感覺有點過於不是題了。

為了表示方便我們先反轉一下數組，然後改為 1-index。

設 $F_i$ 表示 $[1,i]$ 這個局部的最優情況答案，用腳 DP 可以獲得 $60$ 分。

接下來注意到我們可以維護一個前綴次大值來輔助解決答案，所以我們設 $G_{i,0}$ 和 $G_{i,1}$ 表示對於所有 $x\in[1,i]$，$F_x$ 的最大值和次大值。

轉移長這樣：

$$
\begin{aligned}
F_i&=G_{i-1,1}+A_i\\
G_{i,0}&=\max(G_{i-1,0},F_i)\\
G_{i,1}&=\text{second max}(G_{i-1,1},G_{i-1,0},F_i)\\
\end{aligned}
$$

$G_{i,0/1}$ 相處好好的，$F_i$ 非要展示存在感，就很......你們懂吧？

答案其實就是 $G_{n,1}$，$F_i$ 沒用的，把這個嘉豪替換掉。

$$
\begin{aligned}
G_{i,0}&=\max(G_{i-1,0},G_{i-1,1}+A_i)\\
G_{i,1}&=\text{second max}(G_{i-1,1},G_{i-1,0},G_{i-1,1}+A_i)\\
\end{aligned}
$$


對於下面那個東西其實很有意思，我們注意到 $G_{i-1,1}$ 絕對比剩下兩個東西小，所以：

$$
\begin{aligned}
G_{i,0}&=\max(G_{i-1,0},G_{i-1,1}+A_i)\\
G_{i,1}&=\min(G_{i-1,0},G_{i-1,1}+A_i)\\
\end{aligned}
$$

我去這也太好看了，然後抽象一下整個過程，我們記錄一個二元組 $(A,B)$ 滿足 $A\leq B$，那麼每次就相當於得到 $(A+x,B)$，然後如果大小變了就交換一下。

這坨東西完全無法維護，然後我們發現這題值域特別小，所以 $B-A\leq 50$，那其實我們維護兩者的差值 $T$ 是不是好一點？

那麼每次轉移就是 $T\gets |T-x|$，只要知道 $\sum A_i$ 就可以還原出答案。

思考一下咋維護修改，既然現在是一堆復合函數，而且值域很小，那我們可以考慮直接維護區間的函數，每個值對應什麼結果，然後這個東西很好合併，套個線段樹做完了。

```cpp
#include<bits/stdc++.h>
#define All 1,1,n
#define Mid (L+R>>1)
#define Ls(x) (x<<1)
#define Rs(x) (x<<1|1)
using namespace std;
const int N=1e5+5;
const int M=50;
int n,q,A[N],S,F[N<<2][M+5];
void Mrg(int u)
{
	for(int i=0;i<=M;i++)F[u][i]=F[Rs(u)][F[Ls(u)][i]];
}
void Upd(int u,int L,int R,int x)
{
	if(L==R)
	{
		for(int i=0;i<=M;i++)F[u][i]=abs(i-A[L]);
		return;
	}	
	if(x<=Mid)Upd(Ls(u),L,Mid,x);
	else Upd(Rs(u),Mid+1,R,x);
	Mrg(u);
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++)
	{
		cin>>A[n-i+1];
		S+=A[n-i+1];
		Upd(All,n-i+1);
	}
	cout<<(S-F[1][0])/2<<endl;
	for(int i=1,p,x;i<=q;i++)
	{
		cin>>p>>x;p=n-p;
		S-=A[p],A[p]=x,S+=A[p];
		Upd(All,p);
		cout<<(S-F[1][0])/2<<endl;
	}
}
```
