首先考虑怎么压缩状态数。我们注意到将骰子相对的两面交换是简单的：比如我考虑上下两面，我们旋转两下可以交换上下两面和左右两面。如果左右两面相等那么这样自然是对的，如果上下两面相等则不需要交换，如果上下和左右都是一黑一白那么他们必然是 BBWW 的形式，转一下就可以做到交换上下两面。

在此基础上将三个方向任意转动也是简单的，那么我们认为 BB 是 $-1$，BW 是 $0$，WW 是 $1$，然后就可以将所有骰子划分为 $10$ 种本质不同的骰子。我们这么称呼：

* $A_1=(+,+,+)$
* $A_2=(+,+,0)$
* $A_3=(+,+,-)$
* $B_1=(0,0,+)$
* $B_2=(0,0,0)$
* $B_3=(0,0,-)$
* $C_1=(-,-,+)$
* $C_2=(-,-,0)$
* $C_3=(-,-,-)$
* $D=(+,-,0)$

可以看出我们划分 ABCD 四个大类的方法是他的众数。通过简单前缀和可以在每次询问计算每种骰子有多少个。

接下来我们看怎么 check 了。对于一个 $(a,b,c)$ 的三元组，我们要把他重排为 $(x,y,z)$。同时要求 $\sum x=\sum y=0$ 即可。当然要先判骰子总数是不是偶数。不然这么做是错的。

:::info[稍微证一下为什么骰子总数是偶数这么做就是对的。]

考虑为什么他可能是错的。因为当某一个裸露的方向 $0$ 的个数是奇数的时候他其实做不到让每面平衡，但是当骰子总数是偶数且某一面和是 $0$ 的时候无法让 $0$ 的个数是奇数。

:::

我们先试图让 $\sum x+\sum y=0$。初始的 $S=\sum x+\sum y=2(A_1+A_2+A_3-C_1-C_2-C_3)$。我们希望让 $\sum z$ 等于当前的 $S$。我们看一下有什么调整空间。有一些骰子通过旋转能使 $\sum z$ 变化 $2$，而有一些能使 $\sum z$ 变化 $1$。我们设每次变化 $1$ 的变化量是 $\Delta$，那么我们如果有 $S\in  [\Delta-2C_1,\Delta+2A_3]$ 且 $\Delta$ 是偶数就说明这个 $\Delta$ 是可以满足这个条件的。这个式子等价 $\Delta \in[S-2A_3,S+2C_1]$。注意到能变化 $2$ 的都不能变化 $1$，那么将两类（调整量为 $2$ 和调整量为 $1$）骰子区分开是对的。

接下来我们想要让 $\sum x-\sum y=0$。在将 $S$ 调整为 $0$ 后我们只能做交换某个骰子的 $x,y$ 的操作。考虑将骰子按照裸露出的面的差的绝对值（下面称这个“差的绝对值”为绝对差）划分为三类。绝对差为 $0$ 的骰子对于当前问题显然不重要，设绝对差为 $1$ 的骰子有 $u$ 个，绝对差为 $2$ 的骰子有 $v$ 个。显然 $u$ 是一个偶数，否则 $S\ne 0$。

* 如果 $u>0$ 那么一定可以调整。先用 $v$ 将 $|\sum x-\sum y|$ 调整为 0/2，然后用 $u$ 调整即可。
* 否则 $v$ 一定要是偶数。

这些条件加起来就充要了。设 $p=A_2+B_3+D$ 表示可以让 $\sum z$ 加一的骰子的数量，$q=C_2+B_1+D$ 表示可以让 $\sum z$ 减一的骰子的数量。如果 $\Delta >0$ 就要求 $\Delta \in [2,p]$。如果 $\Delta <0$ 就要求 $\Delta \in [-q,-2]$。否则 $\Delta =0$ 需要讨论一点东西。

如果他一个变化 $1$ 都没用（$u=0$）就要求 $v$ 是偶数。$v=D+|\frac{S}{2}|$。当然在实现的时候可以不管绝对值，不影响 $v$ 的奇偶性。

如果他用了某个变化 $1$ 的骰子（$u>0$）那么对 $v$ 无限制。我们要求 $p>0,q>0,p+q-D\ge 2$。也就是说，能选出一个 $+1$ 的骰子和一个 $-1$ 的骰子。

在此基础上还需要让 $\Delta$ 满足 $S=0$ 给予的限制，如果两个限制均能满足（即两个限制所限制的可能的 $\Delta$ 集合有交）则有解。否则无解。

[Link.](https://www.luogu.com.cn/record/309690354)

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int mod=998244353,inf=0x3f3f3f3f3f3f3f3f;
const int N=2e5+10,M=2e5+10;
mt19937 rnd(time(0));
int n,s[N][11],q,cnt[11];
string merge(char x,char y){string s;s+=x;s+=y;return s;}


int f[40][40];

signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	freopen("box.in","r",stdin);
	freopen("box.out","w",stdout);
	cin >> n >> q;
	string WW="WW",WB="WB",BB="BB";
	for ( int i = 1 ; i <= n ; i++ )
	{
		string str;cin >> str;
		if(str[0]<str[1])swap(str[0],str[1]);
		if(str[2]<str[3])swap(str[2],str[3]);
		if(str[4]<str[5])swap(str[4],str[5]);
		map<string,int>cnt;
		cnt[merge(str[0],str[1])]++;
		cnt[merge(str[2],str[3])]++;
		cnt[merge(str[4],str[5])]++;
		if(cnt[WW]==3)s[i][1]=1;
		else if(cnt[WW]==2&&cnt[WB]==1)s[i][2]=1;
		else if(cnt[WW]==2&&cnt[BB]==1)s[i][3]=1;
		else if(cnt[WW]==1&&cnt[WB]==2)s[i][4]=1;
		else if(cnt[WW]==1&&cnt[WB]==1&&cnt[BB]==1)s[i][5]++;
		else if(cnt[WW]==1&&cnt[BB]==2)s[i][6]++;
		else if(cnt[WB]==3)s[i][7]++;
		else if(cnt[WB]==2&&cnt[BB]==1)s[i][8]++;
		else if(cnt[WB]==1&&cnt[BB]==2)s[i][9]++;
		else if(cnt[BB]==3)s[i][10]++;
		else assert(0);
		for ( int j = 1 ; j <= 10 ; j++ )s[i][j]+=s[i-1][j];
	}
	while(q--)
	{
		int l,r;cin >> l >> r;
		if((r-l+1)&1){cout << "No\n";continue;}
		for ( int i = 1 ; i <= 10 ; i++ )cnt[i]=s[r][i]-s[l-1][i];
		
		int A1=cnt[1],A2=cnt[2],A3=cnt[3],B1=cnt[4],B2=cnt[7],B3=cnt[8],C1=cnt[6],C2=cnt[9],C3=cnt[10],D=cnt[5];
		int S=2*(A1+A2+A3-C1-C2-C3);
		int L=S-2*A3,R=S+2*C1;
		int p=A2+B3+D,q=C2+B1+D;
		
		int lf,rt;
		lf=max(L,2ll),rt=min(R,p);
		if(lf<rt||(lf==rt&&lf%2==0)){cout << "Yes\n";continue;}
		
		lf=max(-q,L),rt=min(R,-2ll);
		if(lf<rt||(lf==rt&&lf%2==0)){cout << "Yes\n";continue;}
		
		if(L<=0&&0<=R)
		{
			if((D+S/2)%2==0){cout << "Yes\n";continue;}
			if(p>0&&q>0&&p+q-D>=2){cout << "Yes\n";continue;}
		}
		cout << "No\n";
	}
	return 0;
}
```
