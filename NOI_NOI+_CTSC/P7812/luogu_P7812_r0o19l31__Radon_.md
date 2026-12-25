模拟退火。算是模拟退火裸题了，只不过坑点比较多。第一点，这是一个环，要处理边界值的前后问题。模拟退火计算函数的实现要寻找一个计算时间为 $O(1)$ 的算法。第二点，也是很多题解里并没有提到的，关于为什么要加取地址符，以及为什么不加就会错。第三点，对于第三个点的特殊构造，我们需要特殊处理。前两个坑点在。前两个坑点在代码里都有体现，详见代码注释。除了第三个点，其他的直接模拟退火即可，因为是提交答案题，参数可以尽可能的精确，在经过反复调参后得到以下代码，可以通过除第三个点外的所有。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int times = 1;
const double T1 = 1e-15;
const double Dleta_T = 0.9999993;
int n;
int a[1005];
int p[1005];
int ans;
//rand()函数复杂度太劣了，选择mt19937 
mt19937 rng(rand());
int rand(int l,int r){//生成整数类型的随机数，从l到r 
	return uniform_int_distribution<>(l,r)(rng);
}
double generate(int l,int r){//生成小数类型的随机数，从l到r 
	return uniform_real_distribution<>(l,r)(rng);
}
//把第x位置的权值换为l后的值
void value(int x,int l){
	/*
	如果不是环： 
	A = p[x-2]
	B = p[x-1]
	C = p[x]
	D = p[x+1]
	E = p[x+2]
	是环的情况需要用分支结构判断（或三目运算符）(坑点一) 
	*/
	int A,B,D,E;
	if(x - 2 > 0) A = p[x-2];
	else A = p[x+n-2];
	if(x - 1 > 0) B = p[x-1];
	else B = p[n];
	if(x - n < 0) D = p[x+1];
	else D = p[1];
	if(x - n + 1 < 0) E = p[x+2];
	else E = p[x-n+2];
	int &C = p[x];//带了取地址符 (坑点二) 
	/*
	计算原理类似于计算1到100的数字和后，把数字x换成y
	1.O(n)算法即为把x换为y后再次累加
	2.O(1)算法：把数字和-x+y即可
	其中第二种方法类似于本题的计算方法,但是和第二种方法的唯一区别为此算法会影响到周围的数，需要额外处理，只是思想相同 
	*/
	ans -= (a[A] * a[B] * B + a[B] * C * a[D] + D * a[D] * a[E]) * a[C];
  	C = l;
  	ans += (a[A] * a[B] * B + a[B] * C * a[D] + D * a[D] * a[E]) * a[C];
}
void simulated_annealing(){
	double T0 = 1e15;
	while(T0 >= T1){
		int x = rand(1,n);
		int y = rand(1,n);
		int last = ans;
		//实际上已经交换了，因为C带了取地址符 
		int px = p[x];
		int py = p[y];
		value(y,px);
		value(x,py);
		int Dleta_E = ans - last;
		if(Dleta_E > 0 || exp(Dleta_E/T0) >= generate(0,1));//接受了，不需要做什么 
		else{//不接受 
			ans = last;//保存以前的最优解 
			swap(p[x],p[y]);//交换回来 
		}
		T0 *= Dleta_T; 
	}
}
void work(){
	for(int i=1;i<=times;i++){
		simulated_annealing();
	}
}
signed main(){
	//freopen("10.in","r",stdin);
	//freopen("11.out","w",stdout);
	srand(time(NULL));
	cin >> n;
	for(int i=1;i<=n;i++){
		cin >> a[i];
		value(i,i);
	}
	work();
	cout << ans << endl;
	for(int i=1;i<=n;i++){
		cout << p[i] << " ";
	} 
	return 0;
} 
```

接下来就要考虑第三个特殊构造的点，发现输入就是一个递增的排列，通过上面代码得到的较优解虽然不能获得答案，但能够帮我们找到规律。寻找一个比较接近答案的较优解，发现基本上数字大小是按照两边大中间小来排列的，即为按照山谷的形状分布，我们不妨假设这种山谷的构造方式是最优的，按照此规律构造测试样例即可通过第三个点。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n;
int a[1005];
int p[1005];
int ans;
int cnt = 0;
signed main(){
	cin >> n;
	for(int i=n-1;i>1;i-=2){
		p[++cnt] = i;
	}
	p[++cnt] = 1;
	for(int i=1;i<=n&&cnt<n;i+=2){
		p[++cnt] = i + 1;
	}
	for(int i=1;i<=cnt;i++){
		cout << p[i] << " ";
	}
	cout << endl << ans;
	return 0;
} 
```
