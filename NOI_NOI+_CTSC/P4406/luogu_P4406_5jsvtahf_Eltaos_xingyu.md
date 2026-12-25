### 题目描述

给出 $n$ 个三角形，求它们并的面积。

### 算法

这是一篇用自适应 Simpson 写的题解，主要是因为这个蒟蒻作者只会用扫描线写矩形面积并......

那么，自适应 Simpson 是什么？

**前置芝士**：Simpson 公式

![](https://cdn.luogu.com.cn/upload/image_hosting/j6x9k3qs.png)

（图片来源于[P4525](https://www.luogu.com.cn/problem/P4525)的第二篇题解）

不难发现这个公式的误差巨大：

![](https://cdn.luogu.com.cn/upload/image_hosting/o8sk17ek.png)

（图片来源于百度百科）

蓝色部分是公式求的，黄线是原函数......这误差的确肉眼可见的大。

于是自适应 Simpson 就出现了！！！

**自适应 Simpson** 是什么？

简单讲，就是二分区间，用 Simpson 公式计算二分的区间，如果左右区间结果的和加起来与原来的区间的结果在精度控制范围内，那就行，直接返回答案即可，如果超出了精度控制范围，那就继续二分直到结果在精度范围内。

```cpp
ld simpson(ld l,ld r){
	ld mid=(l+r)/2.0;
	return (4*f(mid)+f(r)+f(l))*(r-l)/6.0;
}

ld ASR(ld l,ld r,ld EPS,ld ans,int dep=4){
	ld mid=(l+r)/2.0;
	ld l_=simpson(l,mid),r_=simpson(mid,r);
	if(fabs(l_+r_-ans)<=EPS&&dep<=0)return ans;
	return ASR(l,mid,EPS,l_,dep-1)+ASR(mid,r,EPS,r_,dep-1);
}
```

也就差不多这样......

注意一点，`ASR` 函数中的 `dep` 参数是强制限定了最少递归次数，以防精度爆炸。

相信大家也关注到了代码中的 `f` 函数，那怎么写 `f` 函数呢？

类似于扫描线，我们固定一个平行于 x/y 轴的线，枚举各个三角形覆盖这条线的区间，最后区间并就行了。

那么这道题就做完了（上代码）：

```cpp
#include<bits/stdc++.h>
using namespace std;
const double Pi=acos(-1);
int n;

struct po{
	double x,y;
}; 
struct vec{
	double A,B,C;//Ax+By+C=0;
};
vector<po> a[1001];
double y[1001];
vec get_vec_from_po(po p,po q){
	vec v;
	v.A=p.y-q.y;
	v.B=q.x-p.x;
	v.C=p.x*q.y-q.x*p.y;
	return v;
}
po get_po_from_vec(vec c,vec d){
	po pp;
	pp.x=((-d.B*c.C+c.B*d.C)/(-c.B*d.A+c.A*d.B));
	pp.y=((-d.A*c.C+c.A*d.C)/(c.B*d.A-c.A*d.B));
	return pp;
}
struct cmp_x{
	bool operator()(const po &c ,const po &d)const{
		return (c.x==d.x)? c.y<d.y:c.x<d.x;
	}
};
#define ld double
struct cmp_x_pair{
	bool operator()(const pair<ld,ld> &e ,const pair<ld,ld> &g)const{
		return e.first<g.first;
	}
};
struct cmp_y{
	bool operator()(const po &e ,const po &f)const{
		return (e.y==f.y)? e.x<f.x:e.y<f.y;
	}
};

const ld eps=1e-4;

vector<pair<ld,ld> > ss;
vector<po> temp;
ld f(ld yy){
	ss.clear();
	vec buff;
	buff.A=0;
	buff.B=1;
	buff.C=-yy;
	for(int k=1;k<=n;k++){
		temp.clear();
		temp=a[k];
		if(yy>temp[2].y||yy<temp[0].y)continue;
		vec b1=get_vec_from_po(temp[0],temp[2]);
		vec b2=get_vec_from_po(temp[1],temp[2]);
		vec b3=get_vec_from_po(temp[0],temp[1]);
		if(temp[1].y==temp[2].y&&temp[2].y==yy){
			po test1=temp[1];
			po test2=temp[2];
			ss.push_back(make_pair((test1.x>test2.x)?test2.x:test1.x,(test1.x<test2.x)?test2.x:test1.x));
		}
		else if(temp[0].y==temp[1].y&&temp[1].y==yy){
			po test1=temp[0];
			po test2=temp[1];
			ss.push_back(make_pair((test1.x>test2.x)?test2.x:test1.x,(test1.x<test2.x)?test2.x:test1.x));
		}
		else if(yy>=temp[1].y){
			po test1=get_po_from_vec(b1,buff);
			po test2=get_po_from_vec(b2,buff);
			ss.push_back(make_pair((test1.x>test2.x)?test2.x:test1.x,(test1.x<test2.x)?test2.x:test1.x));
		}
		else{
			po test1=get_po_from_vec(b1,buff);
			po test2=get_po_from_vec(b3,buff);
			ss.push_back(make_pair((test1.x>test2.x)?test2.x:test1.x,(test1.x<test2.x)?test2.x:test1.x));
		}
	}
	if(ss.empty())return 0;
	sort(ss.begin(),ss.end(),cmp_x_pair());
	double last=ss.begin()->first,an=0;
	for(vector<pair<ld,ld> >::iterator itt=ss.begin();itt!=ss.end();itt++){
		if(last<=itt->second){
			an+=itt->second-max(itt->first,last);
			last=itt->second;
		}
	}
	return an;
}

ld simpson(ld l,ld r){
	ld mid=(l+r)/2.0;
	return (4*f(mid)+f(r)+f(l))*(r-l)/6.0;
}

ld ASR(ld l,ld r,ld EPS,ld ans,int dep=4){
	ld mid=(l+r)/2.0;
	ld l_=simpson(l,mid),r_=simpson(mid,r);
	if(fabs(l_+r_-ans)<=EPS&&dep<=0)return ans;
	return ASR(l,mid,EPS,l_,dep-1)+ASR(mid,r,EPS,r_,dep-1);
}
int d;
int main(){
	d=0;
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	int cnt=0;
	for(int i=1;i<=n;i++){
		po buf;
		cin>>buf.y>>buf.x;
		a[i].push_back(buf);
		cin>>buf.y>>buf.x;
		a[i].push_back(buf);
		cin>>buf.y>>buf.x;
		a[i].push_back(buf);
		stable_sort(a[i].begin(),a[i].end(),cmp_y());
		y[++cnt]=a[i][0].y;
		y[++cnt]=a[i][2].y;
	}
	sort(y+1,y+cnt+1);
	ld anss=0;
	for(int i=1;i<cnt;i++){
		if(fabs(y[i]-y[i+1])<=eps)continue;
		anss+=ASR(y[i],y[i+1],eps,simpson(y[i],y[i+1]));
	}
	cout<<fixed<<setprecision(2)<<anss;
	return 0;
}
/*
3
1 1 1 5 5 1
2 0 4 0 2 2
3 2 5 2 3 4
*/
```

但，你以为这真就完了？

### 一些注意事项/优化

上面那份代码吸氧最多跑 90ms，想抢最优解怎么办？

- 判断一个三角形是否完全包含于另一个三角形（这个蒟蒻作者还没写出来）

- 尽量卡精度

- 一些玄学优化，比如 `inline` 和 `register`，要选合适的编译语言等

于是...最优解就诞生了！

![](https://cdn.luogu.com.cn/upload/image_hosting/abp29ewf.png)

（注：rk2 是我的同学，原来我就是 rk1，但是被他无情的刷了下去......）

代码就不贴了。qwq

### 后记

写这篇题解，还专门去抢了最优解，但是还没写完就被原 rk2 发现了，于是......就发生了抢最优解大战：

具体看[这里](https://www.luogu.com.cn/paste/lle4ti2z)
