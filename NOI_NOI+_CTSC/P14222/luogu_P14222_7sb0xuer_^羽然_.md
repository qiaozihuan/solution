> **专栏文章审核结果**
10-15 11:05
> 
> 很遗憾，您的《P14222 [ICPC 2024 Kunming I] 收集硬币》不符合推荐标准。原因是：应当补充对解法进一步的说明，解法应在代码外使用正常文字书写，而不应只体现在代码中。。

在此提示：第一个代码是单组数据坠机版。对坠机思路仅做粗略解释。

---

大体思路很简单，就是二分。

然而，我们的 check 函数，它有坑。

在此给出一个暑假集训一次模考的时候单组数据版本的阵亡代码（错法：不一定要两个人交替上！可以一个人捡很多另一个只捡那个最远的！！！）：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+10;
struct node
{
	int t;
	int c;
};
int n;
map<int,int>mp;
node a[N];
bool cmp(node a,node b)
{
	if(a.t!=b.t)
	{
		return a.t<b.t;
	}
	return a.c>b.c;
}
bool check(int v)//坠机 check 函数，不一定要两个人交替。
{
	int p1=a[1].c;
	int p2=a[2].c;
	int t1=1;
	int t2=1;
	for(int i=1;i<=n;i++)
	{
		if(p1+v*(a[i].t-t1)>=a[i].c&&p1-v*(a[i].t-t1)<=a[i].c)
		{
			p1=a[i].c;
			t1=a[i].t;
		}
		else if(p2+v*(a[i].t-t2)>=a[i].c&&p2-v*(a[i].t-t2)<=a[i].c)
		{
			p2=a[i].c;
			t2=a[i].t;
		}
		else
		{
			return 0;
		}
	}
	return 1;
}
signed main()
{
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		cin>>a[i].t>>a[i].c;
		mp[a[i].t]++;
		if(mp[a[i].t]>2)
		{
			cout<<-1;
			return 0;
		}
	}
	if(n<=2)
	{
		cout<<0;
		return 0;
	}
	sort(a+1,a+1+n,cmp);
	int l=0,r=1e9;
	while(l<r)
	{
		int mid=(l+r)>>1;
//		cout<<mid<<' '<<check(mid)<<endl;
		if(check(mid))
		{
			r=mid;
		}
		else
		{
			l=mid+1;
		}
	}//正常的二分。
	cout<<r;
	return 0;
}
```

至于为什么上文的代码会坠机……如果我们出一组这样的：

```
1
4
1 2
2 3
3 4
10 114514
```
这个时候，我们让其中一个机器人捡前三个，另一个捡最后一个，明显更优。

所以我们需要考虑到这种情况。

接下来是我们的正确解法：

每次 check 函数，我们可以先命一个人站在第一枚硬币上，然后让这个接第一枚硬币的人在一个点上，另一个人的位置在一个区间里。这个操作很简单，定义三个变量，第一个变量记录点上的机器人在第几枚硬币上，另外两个维护区间里的机器人所在的区间范围（~~我在说什么奇奇怪怪的东西~~）。

然后我们就可以考虑以下 $4$ 种情况：

1. 如果点上的机器人能接到，区间里的机器人接不住，我们就可以让点上的机器人去接，让区间里的机器人扩大活动范围。

2. 如果点上的机器人接不住，区间里的机器人能接到，我们就可以让区间里的机器人去接，交换两个机器人的“职位”：区间里的机器人变成这枚硬币所在的点上的机器人，点上的机器人就可以扩大活动范围，变成区间里的机器人。

3. 如果两个都能接住，我们随便让哪个接都行，也就是上面两种情况合在一起。由于这两个机器人活动的范围有交，所以我们还是要继续维护一个点和一个区间。

4. 这种情况最为简单，两个都接不到，无解。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+10;
struct node
{
	int t;
	int c;
};
int n;
node a[N];
bool cmp(node a,node b)
{
	if(a.t!=b.t)
	{
		return a.t<b.t;
	}
	return a.c>b.c;
}
bool check(int v)
{
	int p=1,l=1,r=1e9;//p：点上的机器人在哪个点上，l 和 r 维护区间。
	for(int i=2;i<=n;i++)
	{
        int d=(a[i].t-a[p].t)*v;
        bool x=(a[p].c-d<=a[i].c&&a[p].c+d>=a[i].c);//点上的机器人能不能接到这个硬币。
        bool y=(l-d<=a[i].c&&r+d>=a[i].c);//区间里的机器人能不能接到这个硬币。
        if(x&&y)//两个机器人都能接到。
        {
            l=max(min(a[p].c-d,l-d),1ll);
            r=min(max(a[p].c+d,r+d),(int)(1e9));
            p=i;
        }
        else if(x)//只有点上的机器人能接到。
        {
            l=max(l-d,1ll);
            r=min(r+d,(int)(1e9));
            p=i;
        }
        else if(y)//只有区间里的机器人能接到。
        {
            l=max(a[p].c-d,1ll);
            r=min(a[p].c+d,(int)(1e9));
            p=i;
        }
        else//都接不到，无解。
        {
            return 0;
        }
	}
	return 1;
}
void solve()
{
    map<int,int>mp;
    cin>>n;
    for(int i=1;i<=n;i++)
    {
        cin>>a[i].t>>a[i].c;
        mp[a[i].t]++;
        if(mp[a[i].t]>2)
        {
            cout<<-1<<endl;
            return;//多测，单组数据扔一个函数里可以直接 return！（直接爽飞）
        }
    }
    if(n<=2)
    {
        cout<<0<<endl;
        return;
    }
    sort(a+1,a+1+n,cmp);
    int l=0,r=1e9;
    while(l<r)//简单的二分~
    {
        int mid=(l+r)>>1;
//		cout<<mid<<' '<<check(mid)<<endl;
        //以上是写炸的时候使用的调试~
        if(check(mid))
        {
            r=mid;
        }
        else
        {
            l=mid+1;
        }
    }
    cout<<r<<endl;
}
signed main()
{
    int t;
    cin>>t;
    while(t--)
    {
        solve();
    }
	return 0;
}
```
