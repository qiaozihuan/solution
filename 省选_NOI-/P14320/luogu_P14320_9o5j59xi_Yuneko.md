~~**有爆标或者证明此做法次数是最小的可以私信我，悬赏 20r。**~~ upd：感谢 [_l_l_](https://www.luogu.com.cn/user/109114) 的证明。

# 题目链接

[「ALFR Round 11」C2 开关灯 (switch) (hd ver.)](https://www.luogu.com.cn/problem/P14320)

# 解题思路

## 算法 1:

我们首先可以进行一次 `1 1 n` 操作，然后再查询 `2 1 n` 的值，设这个值为 $num$，容易得出，$num \in [n - 2, n]$。

那么：

- 若 $num = n-2$，那么损坏的灯泡已经全部显现出来了，我们可以二分，次数为 $2 \log n$ 次，那么总次数为 $2 \log n + 2 = 20$ 次。

- 若 $num = n$，说明两个损坏的灯泡上一次**都反转了**，那么我们只需要再进行一次 `1 1 n` 操作，此时损坏的灯泡已经全部显现出来了，我们可以二分，次数为 $2 \log n$ 次，那么总次数为 $2 \log n + 2 + 1 = 21$ 次。

- 若 $num = n - 1$，此时我们可以先找出一个灯泡，次数为 $\log n$ 次，然后我们只需要再进行一次 `1 1 n` 操作，我们可以将已经找到的这个灯泡将这个灯泡序列分成两半，设之前找到的这个灯泡的位置为 $pos$，那么你可以再查询一次 `2 1 pos-1` 是否有灯泡是点亮的，如果有，则剩下的灯泡在这个区间，否则，剩下的灯泡在另一个区间，总次数为 $2 + 1 + \log n + 1 + \log n = 22$ 次。

操作次数最劣为 $22$ 次，期望得分 $95$ 分。

## 算法 2：

考虑优化算法 1，注意到此时操作次数瓶颈在于 $num=n-1$ 的时候，原因是劈成两半的时候我们会多花费额外的一次询问，考虑规避灯泡 $1$ 的位置来进行询问，考虑还是选取 $mid$ 来进行二分，根据鸽笼原理，两边必定有一边不含灯泡 $1$，我们选取不含灯泡 $1$ 的一边来进行询问，可以在原来的基础上少一次询问，总次数为 $2 + 1 + \log n + \log n = 21$ 次。

期望得分 $100$ 分。

# 参考代码

```cpp
ll a[1000010],vis[1000010],dp[1000010];
ll n,m,k;
ll type,opt,x,y,z,ans;
string s;
vector<ll>G[1000010];
void _clear(){}
ll ask(ll x,ll y,ll z)
{
	cout<<x<<' '<<y<<' '<<z<<endl;
	fflush(stdout);
	if(x<=2 && (y<1 || y>n || y>z || z<1 || z>n))
		while(1);
	if(x==3 && (y<1 || y>n || z<1 || z>n))
		while(1);
	if(x==2)
	{
		ll _;
		cin>>_;
		fflush(stdout);
		return _;
	}
	return 0;
}
void solve()
{
    _clear();
	cin>>n;
//	forl(i,1,38)
//	    ask(2,1,2);
	//ask(3,1,2);
	//return ;
//	if(ask(2,1,n)>n)
//		while(1);
  //  ask(1,1,n-1);
   // ask(1,1,n-1);
	ask(1,1,n);
	ll A=ask(2,1,n);
////	if(A==1)
	//	while(1);
	if(A==n-2)
	{
		ll L=1,R=n,ans1,ans2;
		while(L<R)
		{
			ll Mid=(L+R)/2;
			if(ask(2,1,Mid)==Mid)
				L=Mid+1;
			else
				R=Mid;
		}
		ans1=L;
		L=ans1+1,R=n;
		while(L<R)
		{
			ll Mid=(L+R)/2;
			if(ask(2,ans1+1,Mid)==Mid-(ans1+1)+1)
				L=Mid+1;
			else
				R=Mid;
		}
		ans2=L;
		ask(3,ans1,ans2);
		return ;
	}
	else if(A==n-1)
	{
		ll L=1,R=n,ans1,ans2;
		while(L<R)
		{
			ll Mid=(L+R)/2;
			if(ask(2,1,Mid)==Mid)
				L=Mid+1;
			else
				R=Mid;
		}
		ans1=L;
		ask(1,1,n);
		if(ans1==1)
		{
			L=ans1+1,R=n;
			while(L<R)
			{
				ll Mid=(L+R)/2;
				if(ask(2,ans1+1,Mid)==0)
					L=Mid+1;
				else
					R=Mid;
			}
			ans2=L;
			ask(3,ans1,ans2);
			return ;
		}
		if(ans1==n)
		{
			L=1,R=n-1;
			while(L<R)
			{
				ll Mid=(L+R)/2;
				if(ask(2,1,Mid)==0)
					L=Mid+1;
				else
					R=Mid;
			}
			ans2=L;
			ask(3,ans1,ans2);
			return ;
		}
		L=1,R=n;
		ll Mid=(L+R)/2;
		while(L<R)
		{
			if(Mid<ans1)
			{
				if(ask(2,L,Mid)==0)
					L=Mid+1;
				else
					R=Mid;
			}
			else
			{
				if(ask(2,Mid+(Mid==ans1),R)==0)
					R=Mid-1;
				else
					L=Mid;
			}
			if(L==ans1)
				L++;
			if(R==ans1)
				R--;
			if(Mid<ans1)
				Mid=(L+R)/2;
			else
				Mid=(L+R+1)/2;
		}
		ans2=L;
		ask(3,ans1,ans2);
//		if(!ask(2,1,ans1-1))
//		{
//			L=ans1+1,R=n;
//			while(L<R)
//			{
//				ll Mid=(L+R)/2;
//				if(ask(2,ans1+1,Mid)==0)
//					L=Mid+1;
//				else
//					R=Mid;
//			}
//			ans2=L;
//			ask(3,ans1,ans2);
//			return ;
//		}
//		else
//		{
//			L=1,R=ans1-1;
//			while(L<R)
//			{
//				ll Mid=(L+R)/2;
//				if(ask(2,1,Mid)==0)
//					L=Mid+1;
//				else
//					R=Mid;
//			}
//			ans2=L;
//			ask(3,ans1,ans2);
//			return ;
//		}
	}
	else if(A==n)
	{
		ask(1,1,n);
		ll L=1,R=n,ans1,ans2;
		while(L<R)
		{
			ll Mid=(L+R)/2;
			if(ask(2,1,Mid)==0)
				L=Mid+1;
			else
				R=Mid;
		}
		ans1=L;
		L++,R=n;
		while(L<R)
		{
			ll Mid=(L+R)/2;
			if(ask(2,ans1+1,Mid)==0)
				L=Mid+1;
			else
				R=Mid;
		}
		ans2=L;
		ask(3,ans2,ans1);
		return ;
	}
//	else
//		while(1);
}
```
