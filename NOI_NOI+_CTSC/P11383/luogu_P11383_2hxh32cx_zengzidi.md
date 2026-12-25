~~省流：我不会算**随机化**的正确率~~。

下文 A 指 Bajtyna，B 指 Bitek。

随机化答案并在结尾验证答案在随机数据下正确率较高。\
我们可以在随机化的过程中进行验证，如果后面的值就算全填 $0$ 也无法满足 A 不嫉妒 B 或全填 $1$ 也无法满足 B 不嫉妒 A 的话就直接退出重新随机。这样可以有一定的加快。

但是在更强的数据下会被创飞。\
如输入：
```
500000
1000000000 1 1 1 1 1 1 1 1 1 1 ... 1 1 1 
1000000000 1 1 1 1 1 1 1 1 1 1 ... 1 1 1
```
输出：
```
1 0 0 0 0 0 0 ... 0 0 0
```

实际上重新随机还是太慢了，如果发现这一位的随机结果不满足条件，可以先把这一位取反，再判断一次，如果还是不可行再退出。

然后其实我们只要把上面的样例的 1000000000 移到最后一个就又会被创飞，所以我们可以通过排序把较大的排前面。然后交上去就过了。

:::success[code]
```cpp
//#pragma GCC optimize("Ofast","inline")
#include<bits/stdc++.h>
#define int long long 
#define un unsigned
using namespace std;
const int maxn=5e5+5,inf=1e16,mod=998244353;
const un int P1=837052955885033,P2=942496228041367;
int n;
struct ss
{
	int a,b,id;
}aa[maxn];
bool cmp(ss A,ss B)
{
	return max(A.a,A.b)>max(B.a,B.b);
}
mt19937 rnd(time(0));
int sa,sb;
bool ans[maxn];
bool work()
{
	int sa1=0,sb1=0,mia=inf,mib=inf;
	for(int i=1;i<=n;i++)
	{
		bool now=rnd()&1;
		int sa1_=sa1,sb1_=sb1,mib_=mib,mia_=mia;
		if(!now)
		{
			sb1+=aa[i].b;
			mib=min(mib,aa[i].b);
		}
		else
		{
			sa1+=aa[i].a;
			mia=min(mia,aa[i].a);
		}
		if(sa-sa1<sa1-mia || sb-sb1<sb1-mib)
		{
			now^=1;
			sa1=sa1_,sb1=sb1_,mia=mia_,mib=mib_;
			if(!now)
			{
				sb1+=aa[i].b;
				mib=min(mib,aa[i].b);
			}
			else
			{
				sa1+=aa[i].a;
				mia=min(mia,aa[i].a);
			}
			if(sa-sa1<sa1-mia || sb-sb1<sb1-mib)return 0;
		}
		ans[aa[i].id]=now;
	}
	for(int i=1;i<=n;i++)cout<<ans[i]<<' ';
	return 1;
}
signed main()
{
//	freopen("ex_double.in","r",stdin);
//	freopen("spr3ocen.in","r",stdin);
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>aa[i].a,sa+=aa[i].a;
	for(int i=1;i<=n;i++)cin>>aa[i].b,sb+=aa[i].b;
	for(int i=1;i<=n;i++)aa[i].id=i;
	sort(aa+1,aa+1+n,cmp);
	while(!work()){}
	
	return 0;
}
/*
*/
```

:::
