## 题目分析

首先你需要学会打表和写暴力观察，不然永远别写切 Ad-hoc，赛时我就是一直想性质，最后委托给队友才做出来！！！

本题解所有结论的变形在[这里](https://qoj.ac/download.php?type=attachments&id=2756&r=1)都有证明，可以参考。

### 先给一个暴力

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int T,n,m;
int pl[1000],a[1000],fl;
void dfs(int st,int val){
    a[st]=val;
    if(fl)
        return;
    if(st==n){
        int sum=a[n]+a[1];
        if((sum-1)&sum)
            return;
        else
            pl[n]=__lg(sum);
        sum=0;
        for(int i=1;i<=n;i++)
            sum+=pl[i];
        if(sum&1){
            for(int i=1;i<=n;i++)
                cout<<a[i]<<" \n"[i==n];
            fl=1;
        }
        return;
    }
    for(int i=__lg(val-1)+1;i<=15;i++){
        pl[st]=i;
        dfs(st+1,(1ll<<i)-val);
    }
    return;
}
void Main(){
    cin>>n>>m;
    if(!(n&1)){
        cout<<"NO\n";
        return;
    }
    fl=0;
    dfs(1,m);
    if(fl)
        cout<<"YES\n";
    else
        cout<<"NO\n";
    return;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(nullptr),cout.tie(nullptr);
    for(cin>>T;T;--T)
        Main();
    return 0;
}
```

### 观察性质

首先观察样例发现偶数一定不行，可以打表验证。这里简单证明一下，你尝试找一个二的正次幂设为 $x(x>m)$，你可以通过 $m,x-m,m,x-m,\dots$ 构造一个偶数解，同时你发现调整任何一个数必定影响左右两边导致其一直是偶数。

同时我们考虑尝试是不是 $n$ 是奇数就一定可以？

我们进行尝试：

```plain
10
3 17
5 17
5 19
7 19
5 18
7 18
9 18
11 18
20 18
100 18
```

我们发现似乎 $m$ 奇数一定是可以的，这里沿用上面 $x$ 的定义，每次一定是找最小的 $x$ 然后做减法，直到变成 $1$，然后再反过来变回去。至于为什么一定是奇数和为什么一定是次数最少的我不会证明，但是有规律就一定是对的。

同时确定一个最小次数 $n_{\min}$ 之后剩下的位置填补 $1$ 也可以构造，因为每次填的至少 $2$ 个 $1$ 所以仍然满足性质。

我们接下来尝试考虑 $m$ 非奇数，我们可以把它变成 $2^{h}\times k(2\nmid k)$ 的形式。

我们知道对于 $k$ 一定能够构造出解，我们考虑对所有数乘上 $2^h$ 是否满足奇数，这相当于对每一项乘 $2^{h}$，如果 $h$ 是偶数就可以保证对最后结果的奇偶性没有变化，否则就不行。不成立为啥一定不存在解我不会证明，但是打表发现一定是对的。

实现的话可以做到 $O(T\log m)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int T,n,m,pow2[63];
void Main(){
    cin>>n>>m;
    if(!(n&1)){
        cout<<"NO\n";
        return;
    }
    int cnt=0,cnt2=__builtin_ctz(m);
    if(cnt2&1){
        cout<<"NO\n";
        return;
    }
    m>>=cnt2;
    while(m&(m-1))
        m=pow2[__lg(m-1)+1]-m,cnt++;
    if((cnt<<1|1)<=n)
        cout<<"YES\n";
    else
        cout<<"NO\n";
    return;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(nullptr),cout.tie(nullptr);
    pow2[0]=1;
    for(int i=1;i<=62;i++)
        pow2[i]=(pow2[i-1]<<1);
    for(cin>>T;T;--T)
        Main();
    return 0;
}
```

挂一份赛时代码做纪念：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int unsigned long long
#define endl '\n'
void read(int &sum)
{
	int num = 0;
	char c = getchar();
	while(!isdigit(c))
	{
		c = getchar();
	}
	while(isdigit(c))
	{
		num = num * 10 + (c - '0');
		c = getchar();
	}
	sum = num;
	return;
}
int mi[110];
signed main()
{
	//freopen("J.out","w",stdout);
	mi[0] = 1;
	for(int i = 1;i <= 63;i++)
	{
		mi[i] = mi[i - 1] * 2;
	}
	int T,n,m;
	read(T);
	while(T--)
	{
		read(n);
		read(m);
		if(n % 2 == 0)
		{
			cout << "NO" << endl;
		}
		else
		{
			int t = n / 2;
			for(int i = 1;i <= t;i++)
			{
				int tt = __lg(m) + 1;
				m = mi[tt] - m;
				//cerr << m << endl;
				if((m & (m - 1)) == 0)
				{
					break;
				}
			}
			if((m & (m - 1)) == 0)
			{
				int tt = __lg(m);
				//cout << tt;
				if(tt % 2 == 0)
				{
					cout << "YES" << endl;
				}
				else
				{
					cout << "NO" << endl;
				}
			}
			else
			{
				cout << "NO" << endl;
			}
		}
	}
	return 0;
}
```
