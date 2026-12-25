提供一个不太需要动脑子的做法。

发现 $k$ 比较小，假如我们已经有了一个排列 $1\sim n-1$，

考虑动态的插入一个数 $n$ 的条件：

- 插入的位置左右两边都是 $n-k\sim n-1$ 这几个数之一。
- 插入的位置在开头或末尾，且旁边的数为 $n-k\sim n-1$ 这几个数之一。

我们发现，如果想要维护是否可以插入的信息，  
只需要维护 $n-k\sim n-1$ 是否出现在左/右端，这三个数（少于三个数的可以变成三个数）在原序列中的第一，第二个位置是否相邻，第二，第三个位置是否相邻，以及记录这三个数的相对顺序方便转移。

那么不妨设 $dp_{i,p\in [0,5],0/1,0/1,0/1,0/1}$ 表示以上信息，于是转移也比较显然。  
因为转移式比较多，这里只给出一个例子：

$$dp_{i,0,0,0,1,1}\rightarrow dp_{i+1,1,0,0,1,1}$$

假如原序列是 $p=\{1,3,4,5,2\}$，这样就变成了 $p=\{1,3,4,6,5,2\}$ 了。

---

直接转移是 $O(V^2)$ 的（其中 $V=96$ 为状态数），  
但是本地打表发现真正有效的转移只有 $O(V)$ 个，

于是不妨考虑直接用 ``vector`` 快速访问转移信息，直接一次预处理即可得到所有答案。

时间复杂度 $O(nV)$，可以通过。

实现上要注意不要 ``#define int long long`` 并且优化加法取模，不要使用 ``%`` 运算。  
另外需要滚动数组优化。

代码因为有打表成分所以比较丑，不太建议参考。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=97,p=998244353;
vector<int>a[N],b[N];
int dp[2][N],dp1[2][N],sum[1000005],sum1[1000005];
void init()
	{
	a[1].push_back(49);
	a[1].push_back(57);
	a[3].push_back(51);
	a[3].push_back(59);
	a[5].push_back(53);
	a[5].push_back(61);
	a[7].push_back(55);
	a[7].push_back(63);
	a[8].push_back(56);
	a[8].push_back(57);
	a[9].push_back(1);
	a[9].push_back(3);
	a[9].push_back(5);
	a[9].push_back(7);
	a[9].push_back(33);
	a[9].push_back(37);
	a[9].push_back(41);
	a[9].push_back(45);
	a[10].push_back(58);
	a[10].push_back(59);
	a[11].push_back(35);
	a[11].push_back(39);
	a[11].push_back(43);
	a[11].push_back(47);
	a[12].push_back(60);
	a[12].push_back(61);
	a[13].push_back(9);
	a[13].push_back(11);
	a[13].push_back(13);
	a[13].push_back(15);
	a[14].push_back(62);
	a[14].push_back(63);
	a[20].push_back(36);
	a[20].push_back(44);
	a[21].push_back(37);
	a[21].push_back(45);
	a[22].push_back(38);
	a[22].push_back(46);
	a[23].push_back(39);
	a[23].push_back(47);
	a[24].push_back(40);
	a[24].push_back(44);
	a[25].push_back(41);
	a[25].push_back(45);
	a[26].push_back(42);
	a[26].push_back(46);
	a[27].push_back(43);
	a[27].push_back(47);
	a[28].push_back(8);
	a[28].push_back(10);
	a[28].push_back(12);
	a[28].push_back(14);
	a[28].push_back(52);
	a[28].push_back(53);
	a[28].push_back(60);
	a[28].push_back(61);
	a[29].push_back(9);
	a[29].push_back(11);
	a[29].push_back(13);
	a[29].push_back(15);
	a[30].push_back(54);
	a[30].push_back(55);
	a[30].push_back(62);
	a[30].push_back(63);
	a[33].push_back(81);
	a[33].push_back(89);
	a[35].push_back(83);
	a[35].push_back(91);
	a[37].push_back(85);
	a[37].push_back(93);
	a[39].push_back(87);
	a[39].push_back(95);
	a[40].push_back(88);
	a[40].push_back(89);
	a[41].push_back(17);
	a[41].push_back(19);
	a[41].push_back(21);
	a[41].push_back(23);
	a[41].push_back(65);
	a[41].push_back(69);
	a[41].push_back(73);
	a[41].push_back(77);
	a[42].push_back(90);
	a[42].push_back(91);
	a[43].push_back(67);
	a[43].push_back(71);
	a[43].push_back(75);
	a[43].push_back(79);
	a[44].push_back(92);
	a[44].push_back(93);
	a[45].push_back(25);
	a[45].push_back(27);
	a[45].push_back(29);
	a[45].push_back(31);
	a[46].push_back(94);
	a[46].push_back(95);
	a[52].push_back(68);
	a[52].push_back(76);
	a[53].push_back(69);
	a[53].push_back(77);
	a[54].push_back(70);
	a[54].push_back(78);
	a[55].push_back(71);
	a[55].push_back(79);
	a[56].push_back(72);
	a[56].push_back(76);
	a[57].push_back(73);
	a[57].push_back(77);
	a[58].push_back(74);
	a[58].push_back(78);
	a[59].push_back(75);
	a[59].push_back(79);
	a[60].push_back(24);
	a[60].push_back(26);
	a[60].push_back(28);
	a[60].push_back(30);
	a[60].push_back(84);
	a[60].push_back(85);
	a[60].push_back(92);
	a[60].push_back(93);
	a[61].push_back(25);
	a[61].push_back(27);
	a[61].push_back(29);
	a[61].push_back(31);
	a[62].push_back(86);
	a[62].push_back(87);
	a[62].push_back(94);
	a[62].push_back(95);
	a[66].push_back(2);
	a[66].push_back(6);
	a[67].push_back(3);
	a[67].push_back(7);
	a[68].push_back(4);
	a[68].push_back(6);
	a[69].push_back(5);
	a[69].push_back(7);
	a[70].push_back(34);
	a[70].push_back(38);
	a[70].push_back(42);
	a[70].push_back(46);
	a[70].push_back(50);
	a[70].push_back(51);
	a[70].push_back(58);
	a[70].push_back(59);
	a[71].push_back(35);
	a[71].push_back(39);
	a[71].push_back(43);
	a[71].push_back(47);
	a[74].push_back(10);
	a[74].push_back(14);
	a[75].push_back(11);
	a[75].push_back(15);
	a[76].push_back(12);
	a[76].push_back(14);
	a[77].push_back(13);
	a[77].push_back(15);
	a[78].push_back(54);
	a[78].push_back(55);
	a[78].push_back(62);
	a[78].push_back(63);
	a[82].push_back(18);
	a[82].push_back(22);
	a[83].push_back(19);
	a[83].push_back(23);
	a[84].push_back(20);
	a[84].push_back(22);
	a[85].push_back(21);
	a[85].push_back(23);
	a[86].push_back(66);
	a[86].push_back(70);
	a[86].push_back(74);
	a[86].push_back(78);
	a[86].push_back(82);
	a[86].push_back(83);
	a[86].push_back(90);
	a[86].push_back(91);
	a[87].push_back(67);
	a[87].push_back(71);
	a[87].push_back(75);
	a[87].push_back(79);
	a[90].push_back(26);
	a[90].push_back(30);
	a[91].push_back(27);
	a[91].push_back(31);
	a[92].push_back(28);
	a[92].push_back(30);
	a[93].push_back(29);
	a[93].push_back(31);
	a[94].push_back(86);
	a[94].push_back(87);
	a[94].push_back(94);
	a[94].push_back(95);
	b[9].push_back(1);
	b[9].push_back(3);
	b[9].push_back(5);
	b[9].push_back(7);
	b[9].push_back(33);
	b[9].push_back(37);
	b[9].push_back(41);
	b[9].push_back(45);
	b[11].push_back(35);
	b[11].push_back(39);
	b[11].push_back(43);
	b[11].push_back(47);
	b[13].push_back(9);
	b[13].push_back(11);
	b[13].push_back(13);
	b[13].push_back(15);
	b[28].push_back(8);
	b[28].push_back(10);
	b[28].push_back(12);
	b[28].push_back(14);
	b[28].push_back(52);
	b[28].push_back(53);
	b[28].push_back(60);
	b[28].push_back(61);
	b[29].push_back(9);
	b[29].push_back(11);
	b[29].push_back(13);
	b[29].push_back(15);
	b[30].push_back(54);
	b[30].push_back(55);
	b[30].push_back(62);
	b[30].push_back(63);
	b[41].push_back(17);
	b[41].push_back(19);
	b[41].push_back(21);
	b[41].push_back(23);
	b[41].push_back(65);
	b[41].push_back(69);
	b[41].push_back(73);
	b[41].push_back(77);
	b[43].push_back(67);
	b[43].push_back(71);
	b[43].push_back(75);
	b[43].push_back(79);
	b[45].push_back(25);
	b[45].push_back(27);
	b[45].push_back(29);
	b[45].push_back(31);
	b[60].push_back(24);
	b[60].push_back(26);
	b[60].push_back(28);
	b[60].push_back(30);
	b[60].push_back(84);
	b[60].push_back(85);
	b[60].push_back(92);
	b[60].push_back(93);
	b[61].push_back(25);
	b[61].push_back(27);
	b[61].push_back(29);
	b[61].push_back(31);
	b[62].push_back(86);
	b[62].push_back(87);
	b[62].push_back(94);
	b[62].push_back(95);
	b[70].push_back(34);
	b[70].push_back(38);
	b[70].push_back(42);
	b[70].push_back(46);
	b[70].push_back(50);
	b[70].push_back(51);
	b[70].push_back(58);
	b[70].push_back(59);
	b[71].push_back(35);
	b[71].push_back(39);
	b[71].push_back(43);
	b[71].push_back(47);
	b[78].push_back(54);
	b[78].push_back(55);
	b[78].push_back(62);
	b[78].push_back(63);
	b[86].push_back(66);
	b[86].push_back(70);
	b[86].push_back(74);
	b[86].push_back(78);
	b[86].push_back(82);
	b[86].push_back(83);
	b[86].push_back(90);
	b[86].push_back(91);
	b[87].push_back(67);
	b[87].push_back(71);
	b[87].push_back(75);
	b[87].push_back(79);
	b[94].push_back(86);
	b[94].push_back(87);
	b[94].push_back(94);
	b[94].push_back(95);
	dp1[1][15]=1;
	dp1[1][31]=1;
	dp1[1][47]=1;
	dp1[1][63]=1;
	dp1[1][79]=1;
	dp1[1][95]=1;
	dp[1][15]=1;
	dp[1][31]=1;
	dp[1][47]=1;
	dp[1][63]=1;
	dp[1][79]=1;
	dp[1][95]=1;
	for(int i=4;i<=1000000;i++)
		{
		memset(dp[i&1],0,sizeof dp[i&1]);
		for(int j=0;j<96;j++)
			{
			for(int k=0;k<a[j].size();k++)
				{
				dp[i&1][j]+=dp[(i&1)^1][a[j][k]];
				if(dp[i&1][j]>=p)dp[i&1][j]-=p;
				}
			sum[i]+=dp[i&1][j];if(sum[i]>=p)sum[i]-=p;
			}
		}
	for(int i=4;i<=1000000;i++)
		{
		memset(dp1[i&1],0,sizeof dp1[i&1]);
		for(int j=0;j<96;j++)
			{
			for(int k=0;k<b[j].size();k++)
				{
				dp1[i&1][j]+=dp1[(i&1)^1][b[j][k]];
				if(dp1[i&1][j]>=p)dp1[i&1][j]-=p;
				}
			sum1[i]+=dp1[i&1][j];if(sum1[i]>=p)sum1[i]-=p;
			}
		}
	sum[1]=sum1[1]=1;sum[2]=sum1[2]=2;sum[3]=sum1[3]=6;
	}
void solve()
	{
	int n,k;cin>>n>>k;
	if(k==1)cout<<(n==1?1:2)<<'\n';
	else if(k==2)cout<<sum1[n]<<'\n';
	else cout<<sum[n]<<'\n';	
	}
signed main()
	{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	init();int t;cin>>t;
	while(t--)solve();
	return 0;
	}

```
:::
