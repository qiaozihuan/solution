## 题目解析
有很多个禁止矩形，每种动物不能放在自己的这个矩形里，整个矩形的得分为所有方格上组合数 $\dbinom{x}{2}$ 的和，要求得分最高。

## 简单理解
由组合数 $\dbinom{x}{2}$ 的性质我们可以知道一个方格上放越多点越好，而对于以下两种情况：

**以下四个条件中至少有一个成立：**
- $x_i \ne 1$；
- $y_i \ne 1$；
- $x'_i \ne H$；
- $y'_i \ne W$。

或者

只要有一个点完全没有被矩形覆盖。

那么只需要把所有动物放在 $(1, 1)$ 或者这个未被覆盖的点上，即可以得到最大得分。

再考虑没有未被覆盖的点的情况：
我们需要让损失最小，那么需要找到被矩形覆盖的最少的方格（用二位差分标记），把其余可以放在这个方格的动物全放在这个格子上，算是贪心吧，这时如果我们假定这个点不能被放的动物都能同时放到其他的一个点，就会得到本喵愚蠢的考场代码：

:::warning[喵~]

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const int N=100005;
const int M=5005;
const ll INF=1e18;
struct node
{
    int x,y,xx,yy,c;
}aa[N];
int n,h,w;
ll vis[M][M];
ll diff[M][M];
int main(){
    freopen("chess.in","r",stdin);
    freopen("chess.out","w",stdout);
    ios::sync_with_stdio(false);
    cin.tie(0);
    int cid;
    cin>>cid;
    cin>>n>>h>>w;
    ll sum=0;
    for(int i=1;i<=n;i++)
    {
        cin>>aa[i].x>>aa[i].y>>aa[i].xx>>aa[i].yy>>aa[i].c;
        sum+=aa[i].c;
        
    }
    if(cid>=9&&cid<=10)
    {
        ll ans=(sum)*(sum-1)/2;
        cout<<ans;
        return 0;
    }
    /*for(int i=1;i<=n;i++)
    {
        for(int l=aa[i].x;l<=aa[i].xx;l++)
        {
            for(int r=aa[i].y;r<=aa[i].yy;r++)
            {
                vis[l][r]+=aa[i].c;
            }
        }
    }*/
    for(int i=1;i<=n;i++)
    {
        int x=aa[i].x,xx=aa[i].xx;
        int y=aa[i].y,yy=aa[i].yy;
        int num=aa[i].c;
        diff[x][y]+=num;
        diff[x][yy+1]-=num;
        diff[xx+1][y]-=num;
        diff[xx+1][yy+1]+=num;
    }
    ll minn=INF;
    int l,r;
    for(int i=1;i<=h;i++)
    {
        for(int j=1;j<=w;j++)
        {
            vis[i][j]=diff[i][j]+vis[i-1][j]+vis[i][j-1]-vis[i-1][j-1];
            if(vis[i][j]<minn)
            {
                minn=vis[i][j];
                l=i;
                r=j;
            }
            
            if(vis[i][j]==0)
            {
                ll ans=(sum)*(sum-1)/2;
                cout<<ans;
                return 0;
            }
        }
    }
    //cout<<l<<' '<<r<<'\n';
    //cout<<minn<<'\n';
    /*ll res=0;
    for(int i=1;i<=n;i++)
    {
        if(aa[i].x<=l&&aa[i].xx>=l&&aa[i].y<=r&&aa[i].yy>=r)
        {
            res+=aa[i].c;
        }
    }*/
    ll ans1=(sum-minn)*(sum-minn-1)/2;
    ll ans2=(minn)*(minn-1)/2;
    cout<<ans1+ans2;
    return 0;
}
```

由于考场题目数据太水，这个洛谷的33pts代码在考场拿了80pts喵~

:::

## 考虑优化
上面只考虑了中间点的情况，而经过探索我们可以发现，**每个动物只关注它不能放在哪个角点**，如果除了中间点再放一个点，那么放在角点一定会更优，因为每个矩形的禁止区域都不会同时包含 $4$ 个角，所以**非角点能放的动物，必然也能放到至少一个角上**。如果有两个以上的非角点，我们可以把它们合并到一个角上，得分一定不会变差。

所以只需枚举“两个角点”和“一个非角点 + 一个角点”，即最优的方案其实就是需要**考虑角点**。

所以分两种情况：

1. 考虑两个角点 $p$ 和 $q$ ，把两个角都可以放的动物放在较大的点上。
2. 考虑刚刚算的中间点和一个角点 $k$。

## 复杂度分析
设每个矩形覆盖角点的状态数为 $S$。因为棋盘只有 $4$ 个角点，每个角点有被覆盖和不被覆盖两种状态，所以 $S = 2^4 = 16$。

1. 差分标记：$O(n)$
2. 前缀和统计：$O(S \cdot HW)$
3. 枚举角点：$O(1)$
4. 枚举中间点：$O(S \cdot HW)$

**总计 $O(n + S \cdot HW)$**。由于 $S$ 为常数，因此总复杂度为 $O(n+HW)$。
也是非常的perfect好吧。

## code
:::success[没听懂可以看代码meow~]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;//对2^64取模即用ull 
const int N=100005;
const int M=1005;
const ull INF=1e18;
struct node
{
    int x,y,xx,yy,c;
}aa[N];
int n,h,w;
int a[16][M][M]; 
int diff[16][M][M];//差分 
ull A[16];//用mask这一维度表示每个矩形覆盖的角 统计出来 
int main(){
    //freopen("chess.in","r",stdin);
	//freopen("chess.out","w",stdout);
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>n>>h>>w;
    ull sum=0;
    for(int i=1;i<=n;i++)
    {
        cin>>aa[i].x>>aa[i].y>>aa[i].xx>>aa[i].yy>>aa[i].c;
        sum+=aa[i].c;
        
    }
    for(int i=1;i<=n;i++)
    {
        int x=aa[i].x,xx=aa[i].xx;
        int y=aa[i].y,yy=aa[i].yy;
        int num=aa[i].c;
        int mask=0;
        if (x==1&&y==1)   mask|=1;  
        if (x==1&&yy==w)  mask|=2;  
        if (xx==h&&y==1)  mask|=4;  
        if (xx==h&&yy==w) mask|=8;   
        A[mask]+=aa[i].c;//统计mask 
        diff[mask][x][y]+=num;
        diff[mask][x][yy+1]-=num;
        diff[mask][xx+1][y]-=num;
        diff[mask][xx+1][yy+1]+=num;//二维差分 
    }
    ull ans=0;
    for(int mask=0;mask<16;mask++)
    {
    	for(int i=1;i<=h;i++)
	    {
	        for(int j=1;j<=w;j++)
	        {
	            a[mask][i][j]=diff[mask][i][j]+a[mask][i-1][j]+a[mask][i][j-1]-a[mask][i-1][j-1];
	            //前缀和 
	        }
	    }
	}
	//第一种情况，最优情况在两个角上 
	for(int p=0;p<4;p++) 
	{
        for(int q=0;q<4;q++) 
		{
            if(p==q) continue;
            ull cntP=0,cntQ=0,both=0;
            for(int mask=0;mask<16;mask++) 
			{
                bool canP=!(mask>>p&1);   
                bool canQ=!(mask>>q&1); 
                if(canP) cntP+=A[mask];
                if(canQ) cntQ+=A[mask];
                if(canP&&canQ) both+=A[mask];
            }
            if (cntP<cntQ) cntP-=both;
            else  cntQ-=both;//both丢给较大的 
            ans=max(ans,cntP*(cntP-1)/2+cntQ*(cntQ-1)/2);
        }
    }//统计p和q两个角分别能放的动物数,取both给较大者 
    //第二种情况，选一个中间点和一个角点 
    for(int i=1;i<=h;i++)
    {
    	for(int j=1;j<=w;j++)
    	{
    		if((i==1&&j==1)||(i==1&&j==w)||(i==h&&j==1)||(i==h&&j==w)) continue;
    		//已经算过了 
			ull cnt=0;
    		for(int mask=0;mask<16;mask++)
    		{
    			cnt+=a[mask][i][j];
			}//a[mask][i][j]:禁止矩形覆盖了(i,j)且覆盖了mask 对应角点的动物数量
			//cnt:不能放(i,j)的 
			ull can=sum-cnt;//能放的 
			ull base=(can)*(can-1)/2;//这些能放的都放到(i,j) 
			ull b[4]={0};//b[k]在所有不能放 (i,j) 的动物中，能放角k 的动物总数
			ull c[4][4]={0};//c[p][q]：在所有不能 (i,j)的动物中能同时放角pp和角qq的动物总数
			for(int mask=0;mask<16;mask++)
			{
				if(a[mask][i][j]==0) continue;
				for(int k=0;k<4;k++)
				{
					if((mask>>k&1)==0)
					{
						b[k]+=a[mask][i][j];
					}
				}//算b 
				for(int p=0;p<4;p++)
				{
					for(int q=p+1;q<4;q++)
					{
						if((mask>>p&1)==0&&(mask>>q&1)==0)
						{
							c[p][q]+=a[mask][i][j];
						}
					}
				}//算c 
			}
			for(int k=0;k<4;k++)
			{
				ull cur=b[k];
				ans=max(ans,base+cur*(cur-1)/2); 
			}//先把剩下的都放k角 
			for(int p=0;p<4;p++)
			{
				for(int q=p+1;q<4;q++)
				{
					ull pp=b[p];
					ull qq=b[q];
					ull pq=c[p][q];
					if(pp<qq) pp-=pq;
					else qq-=pq;
					ans=max(ans,base+pp*(pp-1)/2+qq*(qq-1)/2);
				}
			}//其余的放p、q角 
		}
	}
	cout<<ans;
    return 0;
}
```
:::

喵的第一篇紫题题解哦  
感谢观看喵~
