## 题意

激光从 $(0,0)$ 向北发射，谷仓在 $(Bx,By)$，现有 $N$ 面镜子。Bessie 需新增一面镜子（不能与现有镜子位置重合），使得激光经反射后能到达谷仓。求 Bessie 可站的位置总数。

## 思路

由于光路可逆，如果一条经镜子 A 反射的光线最终能够到达谷仓，那么从谷仓逆着发出一条光线，这条光线最终也一定可以到达镜子 A。

考虑光线到达谷仓时四个方向均有可能，于是我们从谷仓分别向四个方向发出光线，再从原点向北发出光线，两组光线之间的交点就是可以放镜子的位置。

那么这时候就可以考虑使用[扫描线](https://oi-wiki.org/geometry/scanning/)的知识了。

本题相当于“二维正交范围”计数：

- 固定从原点出发的垂直线段 $x$，查询从谷仓出发 $y \in [y_1, y_2]$ 的水平线段数量；
- 固定从原点出发的水平线段 $y$，查询从谷仓出发 $x \in [x_1, x_2]$ 的垂直线段数量；

最终答案为两次查询结果之和（减去线段交点在镜子上或重复的情况）。

## 代码实现

参考了[这篇](https://www.cnblogs.com/New-Godess/p/4348899.html)。

不想讲太多，看注释吧。

```cpp
#include <algorithm>
#include <iostream>
#include <cstring>
#include <vector>
#include <map>
using namespace std;
int dx[4]={0,1,0,-1};
int dy[4]={1,0,-1,0};
//方向：0=北、1=东、2=南、3=西（定义的时候不知道咋想的qwq）
int d1[4]={1,0,3,2};// /镜子反射规则：北→东、东→北、南→西、西→南
int d2[4]={3,2,1,0};// \镜子反射规则：北→西、东→南、南→东、西→北
map<int,vector<pair<int,char>>> xx,yy;//存储物体（镜子、起点、谷仓）
//xx[x]=[(y, 物体类型), ...], yy[y]=[(x, 物体类型), ...]
//物体类型：'/''\'表示镜子，'3'表示起点，'9'表示谷仓（3999！） 
vector<pair<int,int>> rd;//激光路径
vector<pair<int,pair<int,int>>> vline,hline;//vline：垂直线段(x,(y1,y2))；hline：水平线段(y,(x1,x2)) 
int n,bx,by;
//树状数组
int tree[100001];
//树状数组-单点更新：位置k增加v（v=1表示开始，v=-1表示结束） 
void update(int k,int v)
{
	while(k<=100000)
	{
		tree[k]+=v;
		k+=k&-k;
	}
}
//树状数组-前缀查询：查询[1,k]的和 
int query(int k)
{
	int sum=0;
	while(k>0)
	{
		sum+=tree[k];
		k-=k&-k;
	}
	return sum;
}
//查找激光下一个碰撞点
//nx,ny传实参，存储下一个碰撞点坐标
//返回值存储下一个碰撞物体类型
//也可以用tuple或者嵌套pair返回
char tonxt(int x,int y,int d,int& nx,int& ny)
{
	int h,v,s;//h固定轴，v移动轴，s步数 
	vector<pair<int,char>> list;//列表 
	if(d==2||d==0)//垂直移动（北/南）：固定x轴，沿y轴移动 
	{
		h=x;
		v=y;
		s=dy[d];
		list=xx[h];
	}
	else//水平移动（东/西）：固定y轴，沿x轴移动 
	{
		h=y;
		v=x;
		s=dx[d];
		list=yy[h];
	}
	//二分查找索引 
	int idx=lower_bound(list.begin(),list.end(),make_pair(v,(char)0))-list.begin();
	idx+=s;//移动到下一个物体的索引 
	char c=' ';//物体类型，初始为空 
	//边界情况 
	if(idx<0)
	{
		v=-1e9-1;
	}
	else if(idx==list.size())
	{
		v=1e9+1;
	}
	else
	{
		v=list[idx].first;
		c=list[idx].second;
	}
	//改变参数 
	if(d==2||d==0)
	{
		nx=h;
		ny=v;
	}
	else
	{
		nx=v;
		ny=h;
	}
	return c;
}
void go(int x,int y,int d)//模拟激光路径 
{
	rd.clear();
	rd.emplace_back(x,y);//记录起点 
	while(1)
	{
		int nx,ny;
		char c=tonxt(x,y,d,nx,ny);//寻找下一个碰撞点 
		rd.emplace_back(nx,ny);//记录路径点 
		//更新当前位置 
		x=nx;
		y=ny;
		//根据镜子类型更新方向 
		if(c=='/')
		{
			d=d1[d];
		}
		else if(c=='\\')
		{
			d=d2[d];
		}
		else break;//停止模拟 
	}
}
void vert()//从路径中提取x坐标相同的水平线段 
{
	vline.clear();
	for(int i=0;i<rd.size()-1;i++)
	{
		if(rd[i].first==rd[i+1].first)//如果垂直 
		{
			vline.emplace_back(rd[i].first,make_pair(min(rd[i].second,rd[i+1].second),max(rd[i].second,rd[i+1].second)));
		}
	}
}
void hori()//从路径中提取y坐标相同的垂直线段 
{
	hline.clear();
	for(int i=0;i<rd.size()-1;i++)
	{
		if(rd[i].second==rd[i+1].second)//如果水平 
		{
			hline.emplace_back(rd[i].second,make_pair(min(rd[i].first,rd[i+1].first),max(rd[i].first,rd[i+1].first)));
		}
	}
}
//统计垂直线段与水平线段的交点数 
int count()
{
	vector<int> y;//收集所有y坐标用于离散化 
	for(auto xtq:vline)
	{
		y.push_back(xtq.second.first);
		y.push_back(xtq.second.second);
	}
	for(auto xtq:hline)
	{
		y.push_back(xtq.first);
	}
	//离散化：排序+去重 
	sort(y.begin(),y.end());
	y.erase(unique(y.begin(),y.end()),y.end());
	//垂直线段 
	vector<pair<int,pair<int,int>>> vdis=vline;
	for(auto& xtq:vdis)
	{
		xtq.second.first=lower_bound(y.begin(),y.end(),xtq.second.first)-y.begin()+1;
		xtq.second.second=lower_bound(y.begin(),y.end(),xtq.second.second)-y.begin()+1;
	}
	//水平线段 
	vector<pair<int,pair<int,int>>> hdis=hline;
	for(auto& xtq:hdis)
	{
		xtq.first=lower_bound(y.begin(),y.end(),xtq.first)-y.begin()+1;
	}
	//扫描线 
	vector<pair<pair<int,int>,int>> scan;
	for(auto xtq:hdis)
	{
		scan.emplace_back(make_pair(xtq.second.first,xtq.first),1);
		scan.emplace_back(make_pair(xtq.second.second,xtq.first),-1);
	}
	sort(scan.begin(),scan.end());
	//遍历统计交点 
	int cnt=0,t=0;
	memset(tree,0,sizeof(tree));
	sort(vdis.begin(),vdis.end());
	for(auto xtq:scan)
	{
		while(t<vdis.size()&&vdis[t].first<xtq.first.first)
		{
			if(vdis[t].second.first+1<=vdis[t].second.second-1) cnt+=query(vdis[t].second.second-1)-query(vdis[t].second.first);//开区间（不统计镜子上的交点）
			t++;
		}
		update(xtq.first.second,xtq.second);
	}
	return cnt;
}
int main()
{
	cin>>n>>bx>>by;
	xx[0].emplace_back(0,'3');
	yy[0].emplace_back(0,'3');
	xx[bx].emplace_back(by,'9');
	yy[by].emplace_back(bx,'9');
	for(int i=1;i<=n;i++)
	{
		int a,b;
		char c;
		cin>>a>>b>>c;
		xx[a].emplace_back(b,c);
		yy[b].emplace_back(a,c);
	}
	for(auto& xtq:xx)
	{
		sort(xtq.second.begin(),xtq.second.end());
	}
	for(auto& xtq:yy)
	{
		sort(xtq.second.begin(),xtq.second.end());
	}
	go(0,0,0);//模拟原点向北发射激光 
	vert();
	vector<pair<int,pair<int,int>>> vln=vline;//备份原点垂直线段 
	hori();
	vector<pair<int,pair<int,int>>> hln=hline;//备份原点水平线段 
	int ans=0;
	//枚举从谷仓分别向四个方向发射激光 
	for(int d=0;d<4;d++)
	{
		int res=0;
		go(bx,by,d);
		vline=vln;
		hori();
		res+=count();//统计原点垂直线段和谷仓水平线段的交点 
		vert();
		hline=hln;
		res+=count();//统计原点水平线段和谷仓垂直线段的交点 
		//路径闭合只算一次，路径非闭合算两次 
		if(rd.front()==rd.back())
		{
			ans+=res;
		}
		else
		{
			ans+=res*2;
		}
	}
	cout<<ans/2<<endl;
	return 0;
}
```
如代码有错欢迎指出！

[另一个版本](https://www.luogu.com.cn/paste/08x9019k)（可读性极差捏 QAQ）。
