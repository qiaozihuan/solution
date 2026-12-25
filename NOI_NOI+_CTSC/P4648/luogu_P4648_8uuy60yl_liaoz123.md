这道题可以帮助你更好地理解曼哈顿距离和切比雪夫距离的转化。核心结论是：$n$ 维空间下的曼哈顿距离可以转化成 $2^{n-1}$ 维下的切比雪夫距离。若原坐标系中的点的坐标为 $(a_1,a_2,\cdots,a_{n-1},a_n)$，则新坐标系中，点的坐标的为 $a_1+\sum_{i=2}^n(\pm a_i)$，共 $2^{n-1}$ 维，其中维的顺序并不重要，某一维整体的正负并不重要，只和坐标是否覆盖了所有的元素的相对正负关系有关。因为切比雪夫距离可以表达曼哈顿距离的关键是考虑到了曼哈顿距离表达式中，每个绝对值内的正负性，每一个维度就会增加 $2$ 中相对的正负关系，必须全部考虑进去才行。

对于本题，$B=1$ 的情况是容易的，排序后二分即可。

$B=2$ 时，由于曼哈顿坐标系中的“圆”呈现一个旋转 $45$ 度后的正方形的形状，并不好计数。因此考虑转化成切比雪夫坐标系，原先坐标为 $(x,y)$ 的点转变为 $(\frac{x+y}{2},\frac{x-y}{2})$。从而两点间的曼哈顿距离等于新坐标系下对应维度的差的较大值，两点距离不超过 $d$ 就等价于新坐标系下两个点两维的坐标之差都不超过 $d$。那么对其中一维进行扫描线，另一维的限制就变成了一个区间，可以使用树状数组计数。

$B=3$ 时，同上，转化成切比雪夫距离，点 $(x,y,z)$ 在新坐标系下的坐标为 $(x+y+z,x-y+z,x+y-z,x-y-z)$。注意到此时坐标非常小，我们可以同样地对其中一位进行扫描线，用三维树状数组维护另外三维即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
int n,d,m,B;ll ans=0;
namespace sub1{
	const int N=1e6+5;
	int a[N];
	void main(){
		for(int i=1;i<=n;i++)
		scanf("%d",&a[i]);
		sort(a+1,a+n+1);
		for(int i=1;i<=n;i++){
			int pos=lower_bound(a+1,a+n+1,a[i]-d)-a;
			ans+=i-pos;
		}
		cout<<ans<<endl;
	}
}
namespace sub2{
	const int N=1e6+5;
	int t[N];
	struct node{
		int x,y;
		bool operator <(const node aa)const{
			return x<aa.x;
		}
	}a[N];
	void insert(int x,int y){
		for(int i=x;i<=3*m;i+=(i&(-i)))
		t[i]+=y;
	}
	int sum(int x){
		int ss=0;x=min(x,3*m);
		if(x<=0)return 0;
		for(int i=x;i;i-=(i&(-i)))
		ss+=t[i];return ss;
	}
	void main(){
		for(int i=1;i<=n;i++){
			scanf("%d%d",&a[i].x,&a[i].y);
			int x=a[i].x,y=a[i].y;
			a[i].x=x+y+m,a[i].y=x-y+m;
		}
		sort(a+1,a+n+1);
		int now=1;
		for(int i=1;i<=n;i++){
			while(now<=n&&a[i].x-a[now].x>d)
			insert(a[now].y,-1),now++;
			ans+=sum(a[i].y+d)-sum(a[i].y-d-1);
			insert(a[i].y,1);
		}
		cout<<ans<<endl;
	}
}
namespace sub3{
	const int N=1e6+5;
	int t[301][301][301];
	struct node{
		int a,x,y,z;
		bool operator <(const node aa)const{
			return a<aa.a;
		}
	}a[N];
	void insert(int x,int y,int z,int d){
		for(int i=x;i<=3*m;i+=(i&(-i)))
		for(int j=y;j<=3*m;j+=(j&(-j)))
		for(int c=z;c<=3*m;c+=(c&(-c)))
		t[i][j][c]+=d;
	}
	int sum(int x,int y,int z){
		int ss=0;
		if(x<=0||y<=0||z<=0)return 0;
		x=min(x,3*m);y=min(y,3*m);z=min(z,3*m);
		for(int i=x;i;i-=(i&(-i)))
		for(int j=y;j;j-=(j&(-j)))
		for(int c=z;c;c-=(c&(-c)))
		ss+=t[i][j][c];return ss;
	}
	int query(int x,int y,int z,int a,int b,int c){
		int ss=0;
		ss+=sum(x,y,z);ss-=sum(a,y,z);ss-=sum(x,b,z);ss-=sum(x,y,c);
		ss+=sum(a,b,z);ss+=sum(a,y,c);ss+=sum(x,b,c);ss-=sum(a,b,c);
		return ss;
	}
	void main(){
		for(int i=1;i<=n;i++){
			int x,y,z;
			scanf("%d%d%d",&x,&y,&z);
			a[i].a=x+y+z;
			a[i].x=x+y-z+m;
			a[i].y=x-y+z+m;
			a[i].z=y+z-x+m;
		}
		sort(a+1,a+n+1);
		int now=1;
		for(int i=1;i<=n;i++){
			while(now<=n&&a[i].a-a[now].a>d)
			insert(a[now].x,a[now].y,a[now].z,-1),now++;
			ans+=query(a[i].x+d,a[i].y+d,a[i].z+d,a[i].x-d-1,a[i].y-d-1,a[i].z-d-1);
			insert(a[i].x,a[i].y,a[i].z,1);
		}
		cout<<ans<<endl;
	}
}
int main(){
	cin>>B;scanf("%d%d%d",&n,&d,&m);m++;
	if(B==1)sub1::main();
	if(B==2)sub2::main();
	if(B==3)sub3::main();
	return 0;
}
```
