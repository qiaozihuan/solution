# 题解：P5554 篮球统计

## 题意

$m$ 次操作：

1. 插入一个函数 `add a v l r` 即记录了 $l$ 到 $r$ 时间段的球的高度，且初始高度为 $a$，速度为 $v$，由公式得其在 $t$ 秒时高度 $h$ 为 $h = -\dfrac 1 2 g (t-l)^2 + (t-l)v + a$ 其中 $g=9.8$。

2. 询问 `query x` 即当 $t=x$ 时 $h$ 最大的是多少，若没有则输出 `Undefined`。

## 考点

1. 将二次函数转化为一次函数维护。

2. 李超线段树。

~~既然都用李超树了卡精度少不了。~~

## 思路

1. 对于 $h = -\dfrac 1 2 g (t-l)^2 + (t-l)v + a$ 我们显然无法直接维护，因为它是一个二次函数，所以我们考虑化简，首先拆开二次项 $h = -\dfrac 1 2 g t^2 + glt -\dfrac 1 2 gl^2 + vt - vl + a$，然后合并同类项 $h = -\dfrac 1 2 g t^2 + (v+gl)t -(\dfrac 1 2 gl+v)l + a$。

2. 可以发现 $h=-\dfrac 1 2 g t^2 + (v+gl)t -(\dfrac 1 2 gl+v)l + a$ 中，$-\dfrac 1 2 gt^2$ 是一个定值，所以我们最后处理，而对于 $(v+gl)t - (\dfrac 1 2 gl+v)l + a$，就变成了一个一次函数，符合 $y=kx + b$ 的形式，考虑使用李超线段树维护。

## 注意事项与技巧

1. 注意使用动态开点，本题会卡。

2. 注意每次比较写成 $x - y > eps$ 保证精度，long double 也别忘了。

3. 小技巧：每次插入与查询时将 $l$ 和 $r$ 乘上 $10^3$ (~~记得开 long long~~) 可以保证查询时都是整数坐标，但是最后求 $h$ 不要忘了除 $10^3$。

## Code

~~有一定注释提示。~~


```cpp
#include<bits/stdc++.h>
#define double long double
#define int long long
using namespace std;

const int N=1e6+15;
const int inf=1e9+15; 
const double g=9.8;
const double eps=1e-9,O=1000.0;

struct lc_segment_tree
{
	int lc,rc;
	int id;
}tr[4*N];
int cnt=0;

struct node 
{
	double k,b;
	double get_y(double x)
	{
		return 1.0*k*x+1.0*b;
	}
}line[N];
int sum=0;

int n,rt;

void update(int &k,int l,int r,int ln,int rn,int loc)
//记得rt要寻址不然就改不到值
{
	if(!k)//动态开点
	{
		k=++cnt;
	}
	int mid=(l+r)>>1;
	//李超线段树常规操作
	if(l>=ln&&r<=rn)
	{
		if(!tr[k].id)
		{
			tr[k].id=loc;
			return;
		}
		if(line[loc].get_y(mid/O)-line[tr[k].id].get_y(mid/O)>eps)
		{
			swap(tr[k].id,loc);
		}
		if(line[loc].get_y(l/O)-line[tr[k].id].get_y(l/O)>eps)
		{
			update(tr[k].lc,l,mid,ln,rn,loc);
		}
		if(line[loc].get_y(r/O)-line[tr[k].id].get_y(r/O)>eps)
		{
			update(tr[k].rc,mid+1,r,ln,rn,loc);
		}
	}
	else
	{
		if(rn<=mid)
		{
			update(tr[k].lc,l,mid,ln,rn,loc);
		}
		else
		{
			if(ln>mid)
			{
				update(tr[k].rc,mid+1,r,ln,rn,loc);
			}
			else
			{
				update(tr[k].lc,l,mid,ln,rn,loc);
				update(tr[k].rc,mid+1,r,ln,rn,loc);
			}
		}
	}
}

int query(int k,int l,int r,int point)
{
	if(!k)//动态开点
	{
		return 0;
	}
	if(l==r)
	{
		return tr[k].id;
	}
	double res=line[tr[k].id].get_y(point/O);
	int ans=tr[k].id;
	int mid=(l+r)>>1;
	int ans1;
	if(point<=mid)
	{
		ans1=query(tr[k].lc,l,mid,point);
	}
	else
	{
		ans1=query(tr[k].rc,mid+1,r,point);
	}
	//注意万一出现负数，有可能当y=0时会比当前答案大，所以注意判断一下
	if(!ans1)
	{
		return ans;
	}
	if(!ans)
	{
		return ans1;
	}
	if(line[ans1].get_y(point/O)-res>eps)
	{
		ans=ans1;
	}
	return ans;
}

signed main()
{
	cin>>n;
	while(n--)
	{
		string opt;
		cin>>opt;
		if(opt=="add")
		{
			double a,v,l,r;
			
			cin>>a>>v>>l>>r;
			line[++sum]=(node){1.0*(v+g*l),1.0*a-(1.0*g/2*l+v)*l};
			update(rt,-inf,inf,(int)(l*O),(int)(r*O),sum);
			//坐标*1000 不然会不断向下查询
		}
		else
		{
			double tim;
			cin>>tim;
			int loc=query(rt,-inf,inf,(int)(tim*O));
			//其实返回线段编号与y值都可以，看个人喜好
			if(!loc)
			{
				cout<<"Undefined"<<endl;
			}
			else
			{
				double tmp1=-g/2*tim*tim*(double)1.0;
				double tmp2=(double)1.0*line[loc].k*tim;
				double tmp3=(double)1.0*line[loc].b;
				printf("%.10Lf\n",((double)(tmp1+tmp2+tmp3)));
//				cout<<(-g/2*tim*tim+line[loc].k*tim+line[loc].b)<<endl;
			}
		}
	}
	return 0;
}
```
