## 题意

平面上，有 $ n $ 条互不相交的线段 $ ( a , b ) \rightarrow ( p , q ),a < p, b < q $，$ a , b , c , d $ 都是整数；指定起点 $ (0 , 0) $，每此跳到从当前线段的 $ ( p , q )$ ，从 $ ( p , q ) $ 向下引铅垂射线，当前线段变为第一条与射线相交的线段；若无线段与之相交，则结束；统计结束前经过了多少条线段。


## 题解

考虑直接模拟 $ \mathcal O ( n ^ 2 ) $，可以用以下方法优化：

平衡树维护纵坐标可行性，扫描线维护横坐标可行性，时间复杂度 $ \mathcal O ( n \log n ) $。

### 纵坐标


线段间都不相交，如何比较“谁高谁低”？

- 当 $ p_2 = p_1 $：

  这个好办，直接比较 $q_1,q_2$；

- 当 $ p_2 > p_1 $：

  交换两条线段，按下一类讨论；

- 当 $ p_2 < p_1 $：

  如图：


  ![请联系作者修图](https://cdn.luogu.com.cn/upload/image_hosting/9ia8sxfg.png)

将黄线斜率和黑线斜率比较，可以确定红线/绿线与黑线的“纵坐标”大小关系。

这实际上是平衡树的排序函数，我们需要查找当前线段的合法前驱。

下面讨论如何保证平衡树内的线段合法。

### 横坐标

令当前线段编号为 $ v $；

#### 排序

扫描线，线段拆点按 $ x $ 升序为第一关键字，$ y $ 升序为第二关键字排序。

按 $ x $ 排序，保证平衡树内没有 $ \exists i \in \text{set}, a_i > p_v $；【$ A $】

按 $ y $ 排序，保证平衡树不遗漏 $ \forall i \le n, a_i = p_v \land b_i \le q_v $。【$ B $】

#### 过程

- 当前点是某条线段的起始点：
  
  将该线段加入平衡树。
  
- 当前点是某条线段的终点：
  
  - 不是当前线段的终点：
  
    将该线段从平衡树中删除。（保证平衡树内没有 $ \exists i \in \text{set}, p_i < p_v $）【$ C $】
  
  - 是当前线段的终点：
  
  	 查找此时平衡树内的前驱：
     
     1. 存在，答案加一，把当前线段改为前驱，删除当前线段；
     
     2. 不存在，结束。

可以证明，【$ A, B, C $】是线段横坐标合法的充分条件。

## CODE

讲的很清楚了，就不放注释了。


```cpp
#include <bits/stdc++.h>
using namespace std;

const int N=3e5;
int n;

struct seg{
	int a,b,p,q,ind;
	void scan(int i){
		scanf("%d%d%d%d",&a,&b,&p,&q);
		ind=i;
	}
	bool operator<(const seg &s) const{
		if(p<s.p)
			return 1ll*(s.p-p)*(s.q-s.b)<1ll*(s.p-s.a)*(s.q-q);
		else
			return 1ll*(p-s.p)*(q-b)>1ll*(p-a)*(q-s.q);
	}
}s[N];

struct pnt{
	int a,b,sg;
	bool operator<(const pnt &s) const{
		if(a==s.a) return b<s.b;
		return a<s.a;
	}
}p[N];

int main() {
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
		s[i].scan(i),p[i*2-1]={s[i].a,s[i].b,i},p[i*2]={s[i].p,s[i].q,i};
	set<seg> t;
	int cur=1,ans=1;
	t.insert(s[1]);
	sort(p+1,p+2*n+1);
	for(int i=2;i<=2*n;i++){
		pnt u=p[i];
		if(p[i].a==s[p[i].sg].a) //is start
			t.insert(s[p[i].sg]);
		else // is end
			if(u.sg==cur) //is current end
			{
				auto it=t.find(s[p[i].sg]);
				if(it==t.begin()) break;
				auto _it=it;
				--_it;
				t.erase(it);
				cur=_it->ind;
				ans++;
			}
			else
				t.erase(s[p[i].sg]);//delete
	}
	cout<<ans;
	return 0;
}
```

参考：[uscao.org](http://usaco.org/current/data/sol_hillwalk.html)
