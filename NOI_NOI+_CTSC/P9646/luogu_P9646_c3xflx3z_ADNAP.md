### 首先先来看看折叠的条件

假设小的那一部分折过去后，有 $0$ 和 $1$ 的部分重叠，是无法裁剪的。因此，只能是 $1$ 和 $1$ 重叠，$0$ 和 $0$ 重叠，又因为折叠的对称轴是单元格间的线，换句话说，小的一面跟大的一面的对应的部分是完全对称的，也就是回文串，并且可以发现这个回文串一定是能够的到小的一面的边界的。因为是回文串，还要对是否能够得着边界，只有够得到边界我们才能折叠，所以我们使用 Manacher 算法。

### 接下来是折叠之后的等价情况

因为小的部分折过去之后大的部分 $0$ 的部分还是 $0$，$1$ 还是 $1$ 并不影响大的部分的裁剪，而是小的部分可以在大的部分裁剪过程中顺带裁剪了，于是相当于只用裁剪大的部分。

### 那么能折叠就折叠是不是最优的？

如果我们固定折叠的对称轴，那么折叠前在对称轴两侧连接的部分减半，前后都是只用剪 $1$ 次；而对于与对称轴不连接的部分，折叠前被对称轴分成两半，需要裁剪 $2$ 次，折叠后重叠，只用剪 $1$ 次。

综上，不管是不是跟折叠的对称轴连接的裁剪部分，折叠后都不会比原来更劣，换句话说，能折叠就折叠一定是最优的策略或者最优的策略之一。

### 折叠的顺序是否影响答案？

先考虑横着折之间的顺序，竖着着同理。

假设现在有两个折叠的对称轴，将整张纸分为了 $3$ 个部分。因为折叠后等价于取最大的一面，这与顺序无关，所以横着折之间的顺序是不影响结果的。

再考虑横着折和竖着折之间的顺序。

同样的，最后保留的一面一定是长和宽最长的两边，也和折叠顺序无关。

综上，折叠的顺序是不影响答案的。

### 总而言之

我们可以先对横着折考虑，能折就折；然后对竖着折考虑，能折就折。

在折叠过程中记录最大的一面的左上角坐标和右下角下标。

最后就是求最大的一面中有多少块独立的 $0$ ，只需要用dfs染块判断即可，这样的复杂度最高是 $2nm$，也就是 $nm$ 级别，常数也不大。

### 代码实现分析

所以我们可以对于横着和竖着，先跑一遍第一个字符串的 Manacher 中的 $p_i$ ，然后后面的字符串记录在 $pp_i$ 中，只用当对于一个固定的位置 $i$，每个字符串都能够到小的一面的边界才能折叠。所以如果 $p_i$ 和 $pp_i$ 是不一样的话，说明一定有一个是小的，一定有一个够不到边界，这时我们把 $p_i$ 记为 $0$，表示这个位置不可能作为折叠的对称轴。最后从左到右跑一遍 $p$ 数组，如果有能够够到边界的位置，则折叠，并且更新最大的一面的左上角和右下角的坐标。

当然，这得注意的是 Manacher 算法是从左到右更新答案数组的，没有后效性，不需要清空答案数组，清空了也会 [TLE](https://www.luogu.com.cn/record/147417246)。

最后dfs一遍我们就可以得到答案了

然后，我们就发现 [TLE](https://www.luogu.com.cn/record/147414866) 了。

原因是，我们在折叠的过程中是从左到右折叠的，如果每次只折一点点， Manacher 就会跑很多次，造成了时间复杂度为 $O(Tn^2m^2)$，确实可以造成超时，于是我们添加以下优化：

每次从中间开始找折叠的位置，这样理想情况是每次能够对半折，不仅折叠的次数减少了，跑 Manacher 也更快了，都是 $logn$ 级别，总时间复杂度是 $O(Tnm)$。

### Code
```
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<ll,ll> PLL;
#define x first
#define y second
const ll N=1e5+1e4,M=1e3+1e2;
ll T;
ll n,m;
string s[N*20];
//不要用char，n和m的大小可能不均衡
char b[N*20];
ll p[N*20];
ll pp[N*20];
PLL p1,p2;
//分别记录最大的一面的左上角和右下角的坐标
ll k;
void init(ll res)
{
    b[k++]='$',b[k++]='#';
    for(ll i=p1.y-1;i<p2.y;i++)b[k++]=s[res][i],b[k++]='#';
    b[k++]='^';
}
void init2(ll res)
{
    b[k++]='$',b[k++]='#';
    for(ll i=p1.x;i<=p2.x;i++)b[k++]=s[i][res],b[k++]='#';
    b[k++]='^';
}
void manacher(ll res)
{
    ll mr=0,mid;
    if(res==p1.x)
    {
        for(ll i=1;i<k;i++)
        {
            if(i<mr)p[i]=min(p[mid*2-i],mr-i);
            else p[i]=1;
            while(b[i-p[i]]==b[i+p[i]])p[i]++;
            if(i+p[i]>mr)
            {
                mr=i+p[i];
                mid=i;
            }
        }
    }
    else
    {
        for(ll i=1;i<k;i++)
        {
            if(i<mr)pp[i]=min(pp[mid*2-i],mr-i);
            else pp[i]=1;
            while(b[i-pp[i]]==b[i+pp[i]])pp[i]++;
            if(i+pp[i]>mr)
            {
                mr=i+pp[i];
                mid=i;
            }
        }
        for(ll i=1;i<k;i++)
            if(p[i]!=pp[i])p[i]=1;
    }
}//manacher模版
void manacher2(ll res)
{
    ll mr=0,mid;
    if(res==p1.y-1)
    {
        for(ll i=1;i<k;i++)
        {
            if(i<mr)p[i]=min(p[mid*2-i],mr-i);
            else p[i]=1;
            while(b[i-p[i]]==b[i+p[i]])p[i]++;
            if(i+p[i]>mr)
            {
                mr=i+p[i];
                mid=i;
            }
        }
    }
    else
    {
        for(ll i=1;i<k;i++)
        {
            if(i<mr)pp[i]=min(pp[mid*2-i],mr-i);
            else pp[i]=1;
            while(b[i-pp[i]]==b[i+pp[i]])pp[i]++;
            if(i+pp[i]>mr)
            {
                mr=i+pp[i];
                mid=i;
            }
        }
        for(ll i=1;i<k;i++)
            if(p[i]!=pp[i])p[i]=1;
    }
}
void dfs(ll xx,ll yy)
{
	if(xx<p1.x||xx>p2.x)return ;
	if(yy<p1.y-1||yy>p2.y-1)return ;
	if(s[xx][yy]=='1')return ;
	s[xx][yy]='1';
	dfs(xx+1,yy);
	dfs(xx-1,yy);
	dfs(xx,yy+1);
	dfs(xx,yy-1);
}//找连通块
PLL p3,p4;
ll ans;
signed main()
{
    cin>>T;
    while(T--)
    {
        cin>>n>>m;
        p1.x=1,p1.y=1;
        p2.x=n,p2.y=m;
        for(ll i=1;i<=n;i++)cin>>s[i];
        while(p1.y!=p2.y)
        {
        	k=0;
            init(p1.x);
            manacher(p1.x);
            for(ll i=p1.x+1;i<=p2.x;i++)
            {
                k=0;
                init(i);
                manacher(i);
            }
            bool flag=false;
            p3.x=p1.x,p3.y=p1.y,p4.x=p2.x,p4.y=p2.y;
            for(ll i=(k/2+1-((k/2)&1));i>=3;i-=2)
            {
                if(p[i]>=2)
                {
                    if(i-p[i]==0)
                    {
                        p1.y+=(i-1)/2;
                        flag=true;
                        goto here;
                    }
                    else if(i+p[i]==k-1)
                    {
                        p2.y=p2.y-(k-i)/2+1;
                        flag=true;
                        goto here;
                    }
                }
            }
            for(ll i=(k/2+1-((k/2)&1))+2;i<k;i+=2)
            {
                if(p[i]>=2)
                {
                    if(i-p[i]==0)
                    {
                        p1.y+=(i-1)/2;
                        flag=true;
                        goto here;
                    }
                    else if(i+p[i]==k-1)
                    {
                        p2.y=p2.y-(k-i)/2+1;
                        flag=true;
                        goto here;
                    }
                }
            }
            if(p1.x==p3.x&&p1.y==p3.y&&p2.x==p4.x&&p2.y==p4.y)break;
			if(!flag)break;
            here:;
            if(p1.x==p3.x&&p1.y==p3.y&&p2.x==p4.x&&p2.y==p4.y)break;
            //折叠不了就退出，下同
        }
        
        while(p1.x!=p2.x)
        {
            k=0;
            init2(p1.y-1);
            manacher2(p1.y-1);
            for(ll i=p1.y;i<p2.y;i++)
            {
                k=0;
                init2(i);
                manacher2(i);
            }
            bool flag=false;
            p3.x=p1.x,p3.y=p1.y,p4.x=p2.x,p4.y=p2.y;
            for(ll i=(k/2+1-((k/2)&1));i>=3;i-=2)//从中间开始找
            {
                if(p[i]>=2)
                {
                    if(i-p[i]==0)
                    {
                        p1.x+=(i-1)/2;
                        flag=true;
                        goto here2;
                    }
                    else if(i+p[i]==k-1)
                    {
                        p2.x=p2.x-(k-i)/2+1;
                        flag=true;
                        goto here2;
                    }
                }
            }
            for(ll i=(k/2+1-((k/2)&1))+2;i<k;i+=2)
            {
                if(p[i]>=2)
                {
                    if(i-p[i]==0)
                    {
                        p1.x+=(i-1)/2;
                        flag=true;
                        goto here2;
                    }
                    else if(i+p[i]==k-1)
                    {
                        p2.x=p2.x-(k-i)/2+1;
                        flag=true;
                        goto here2;
                    }
                }
            }
            if(p1.x==p3.x&&p1.y==p3.y&&p2.x==p4.x&&p2.y==p4.y)break;
		    if(!flag)break;
            here2:;
            if(p1.x==p3.x&&p1.y==p3.y&&p2.x==p4.x&&p2.y==p4.y)break;
        }
        ans=0;
        for(ll i=p1.x;i<=p2.x;i++)
        {
        	for(ll j=p1.y-1;j<p2.y;j++)
        	{
        		if(s[i][j]=='0')
        		{
        			ans++;
         			dfs(i,j);
				}
			}
		}
		cout<<ans<<"\n";
    }
}
```
