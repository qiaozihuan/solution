[题目传送门 P1222](https://www.luogu.com.cn/problem/P1222)

[题目传送门 P3219](https://www.luogu.com.cn/problem/P3219)

### 算法

这是一篇用自适应 Simpson 写的题解，主要是因为这个蒟蒻作者只会用扫描线写矩形面积并......

那么，自适应 Simpson 是什么？

**前置芝士**：Simpson 公式

![](https://cdn.luogu.com.cn/upload/image_hosting/j6x9k3qs.png)

（图片来源于 [P4525](https://www.luogu.com.cn/problem/P4525)的第二篇题解）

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

类似于扫描线，我们固定一个平行于 $x/y$ 轴的线，枚举各个三角形覆盖这条线的区间，最后区间并就行了。

那么这道题就做完了（上代码，有些未使用的函数，代码奇丑，所以就尽量不要抄哦 qwq）：

```cpp
#include<bits/stdc++.h>
using namespace std;
const double Pi=acos(-1);
int n;

struct po{
	long double x,y;
}; 
struct vec{
	long double A,B,C;//Ax+By+C=0;
	double dis;
};
vector<po> a[10001];
int y[10001];
bool cmp(vec a,vec b){
	if(a.dis<b.dis)return 1;
	else if(a.dis>b.dis)return 0;
	else if(a.B==0&&b.B==0){
		return a.dis*(-a.C/a.A)<b.dis*(-b.C/b.A);
	}
	else if(a.dis==0&&b.dis==0)return -a.C/a.B>-b.C/b.B;
	else return a.dis*(-a.C/a.B)>b.dis*(-b.C/b.B);
}
vec get_vec_from_po(po p,po q){
	vec v;
	v.A=p.y-q.y;
	v.B=q.x-p.x;
	v.C=p.x*q.y-q.x*p.y;
	v.dis=atan2(q.y-p.y,q.x-p.x);
	return v;
}
double cross3(po s,po d,po f){
	return ((d.x-s.x)*(d.y-f.y)-(d.x-f.x)*(d.y-s.y));
}
po get_po_from_vec(vec c,vec d){
	po pp;
	pp.x=((long double)(-d.B*c.C+c.B*d.C)/(long double)(-c.B*d.A+c.A*d.B));
	pp.y=((long double)(-d.A*c.C+c.A*d.C)/(long double)(c.B*d.A-c.A*d.B));
	return pp;
}
bool compare_po_and_vec(po f,vec g){
	if(g.B==0){
		return (double)((f.x+g.C/g.A)*g.dis)>0;
	}
	if(g.A==0){
		if(g.dis==0)return (double)((f.y+g.C/g.B))<0;
		else return (double)((f.y+g.C/g.B))>0;
	}
	long double yy=-f.x*(g.A/g.B)-(g.C/g.B);
	return (double)((yy-f.y)*(-g.A/g.B)*g.dis)>0;
}
struct cmp_x{
	bool operator()(const po &c ,const po &d)const{
		return (c.x==d.x)? c.y<d.y:c.x<d.x;
	}
};
#define ld long double
const ld eps=1e-9;
struct cmp_x_pair{
	bool operator()(const pair<ld,ld> &e ,const pair<ld,ld> &g)const{
		return (fabs(e.first-g.first)<=eps)? e.second<g.second:e.first<g.first;
	}
};
struct cmp_y{
	bool operator()(const po &e ,const po &f)const{
		return (fabs(e.y-f.y)<=eps)? e.x<f.x:e.y<f.y;
	}
};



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
		else if(yy>=temp[1].y-eps){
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
	long double last=ss.begin()->first,an=0;
	for(vector<pair<ld,ld> >::iterator itt=ss.begin();itt!=ss.end();itt++){
		if(last<=itt->second){
			an+=itt->second-max(itt->first,last);
			last=itt->second;
		}
	}
//	cout<<yy<<" "<<an<<endl;
	return an;
}

ld simpson(ld l,ld r){
	ld mid=(l+r)/2.0;
	return (4*f(mid)+f(r)+f(l))*(r-l)/6.0;
}

ld ASR(ld l,ld r,ld EPS,ld ans,int dep=2){
	ld mid=(l+r)/2.0;
	ld l_=simpson(l,mid),r_=simpson(mid,r);
	if(fabs(l_+r_-ans)<EPS&&dep<0)return (l_+r_+ans)/2;
	return ASR(l,mid,EPS,l_,dep-1)+ASR(mid,r,EPS,r_,dep-1);
}
int main(){
	
	cin>>n;
	int cnt=0;
	for(int i=1;i<=n;i++){
		po buf;
		int tempx,tempy,tempm;
		cin>>tempx>>tempy>>tempm;
		buf.x=tempx;
		buf.y=tempy;
		a[i].push_back(buf);
		y[++cnt]=buf.y;
		buf.x=tempx+tempm;
		buf.y=tempy;
		a[i].push_back(buf);
		y[++cnt]=buf.y;
		buf.x=tempx;
		buf.y=tempy+tempm;
		a[i].push_back(buf);
		y[++cnt]=buf.y;
		sort(a[i].begin(),a[i].end(),cmp_y());
	}
	sort(y+1,y+cnt+1);
	cnt=unique(y+1,y+cnt+1)-y-1;
	ld anss=0;
	for(int i=1;i<cnt;i++){
		anss+=ASR(y[i],y[i+1],eps,simpson(y[i],y[i+1]));
	}
	cout<<fixed<<setprecision(1)<<anss;
    return 0;
}
```

但，你以为这真就完了？

### 一些注意事项/优化

上面那份代码吸氧都会 TLE，怎么办？

- 判断一个三角形是否完全包含于另一个三角形

- 不要在 `f` 函数内部排序，尽量调到外面先按类似于 `f` 函数的方式排序。

- 尽量卡精度

- 一些玄学优化，比如 `inline` 和 `register`，要选合适的编译语言等

这样就能 AC 了。

代码就不贴了。qwq
