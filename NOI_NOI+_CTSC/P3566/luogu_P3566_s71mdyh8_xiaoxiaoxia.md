# [[POI2014] KLO-Bricks](https://www.luogu.com.cn/problem/P3566)

## 题目大意：
给你每种颜色的砖块数量，相同颜色的砖块不能放在一起，两头颜色已经确定，构造一种方案，或者输出无解。

## 思路概述：
首先这道题我们不妨先思考一个特殊的情况，就是如果它每种颜色的砖块数量都是一样的，那么肯定是 $123123123$ 这样子循环，所以为了变成这个样子，我们就需要将这些砖块给他抹掉。那么思路就变得清晰了，就是每次去颜色最多的方块放上去。但是因为结尾的方块会影响，所以呢如果有同样多数量的，优先取后面的。然后因为每次都要取最大值的，所以可以使用优先队列维护。然后格式一定要注意，千万注意。

```cpp
#include<bits/stdc++.h>
using namespace std;
int ans[1000009];
int n,b,e,tot,now;
struct node
{
	int col,num;
};
bool operator <(node x,node y)
{
    return (x.num==y.num)?x.col!=e:x.num<y.num;
}
priority_queue<node> que;
int main ()
{
    cin>>n>>b>>e;
    for(int i=1;i<=n;i++)
    {
        int x;
        cin>>x;
        tot+=x;
        if(i==b) 
			x--;
        if(i==e) 
			x--;
        if(x>0) 
			que.push((node){i,x});
        else if(x<0) 
		{
			cout<<0<<endl;
			return 0;
		}
    }
    ans[1]=b;
	now=b;
    for(int i=2;i<tot;i++)
    {
        node tn=que.top();
		que.pop();
        int top=tn.col,tmp=tn.num;
        if(top==now)
        {
			if(!que.empty())
            {
                node noww=que.top();
				que.pop();
                int tpp=noww.col,tep=noww.num;
                ans[i]=tpp;
                now=tpp;
                if(tep>1)
                    que.push((node){tpp,tep-1});
                que.push(tn);
                continue ;
            }
            else
            {
                printf("0");
                return 0;
            }			
		}
        now=top;
        ans[i]=top;
        if(tmp>1)
            que.push((node){top,tmp-1});
    }
    ans[tot]=e;
    for(int i=1;i<tot;i++)
    {
		if(ans[i]==ans[i+1]||!ans[i])
        {
            cout<<0<<endl;
            return 0;
        }		
	}
    for(int i=1;i<=tot;i++)
    {
        cout<<ans[i];
        if(i!=tot)
            cout<<" "<<endl;//这个格式坑了我，导致WA40
    }
    return 0;
}
```
