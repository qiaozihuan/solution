一道很好的容斥 dp

题目要求我们取不多于 $k$ 对女大于男，那就是至少 $n-k$ 对男大于女。由于将男伴的身高排序后，比其身高矮的女性的数量单调，所以可以很轻松地求到哪个男伴有多少对男大于女的方案数。这容易想到进行 dp 转移。转移数组为 $dp_{i,j}$ 其中 $i$ 表示转移到第几个人，$j$ 表示有钦定了多少对男大于女，而 dp 内存的是方案数。

由于我们钦定了男大于女数目，所以最终的男大于女肯定不少于这个数，容易想到容斥，由于我们已经知道了钦定了几个位置的人，所以未钦定的地方可以直接排列求出，而钦定几个的方案数可以通过容斥参数加二项式反演系数求出。

::::info[CODE]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=210;
struct hll {
	vector<int>num;
	hll(int a=0) {
		if(a==0) {
			num.push_back(0);
			return;
		}
		while(a) {
			num.push_back(a%10);
			a=a/10;
		}
	}
	unsigned long long size() {return num.size();}
	void push_back(int a) {num.push_back(a);}
	void clear() {num.clear();}
	void out() {
		while(!num.empty()&&num.back()==0)num.pop_back();
		if(num.size()==0)num.push_back(0);
		for(int i=num.size()-1;i>=0;i--)cout<<num[i];
		cout<<'\n';
	}
	void up() {
		int on=0;
		for(int i=0;i<num.size();i++) {
			num[i]+=on;
			on=num[i]/10;
			num[i]%=10;
		}
		while(on!=0)num.push_back(on%10),on=on/10;
	}
	void down() {
		for(int i=0;i<num.size();i++) {
			if(num[i]>=0)continue;
			int add=(-num[i]+9)/10;
			num[i]+=add*10;
			num[i+1]-=add;
		}
	} 
	int& operator[](int a) {
		return num[a];
	}
	bool operator==(hll h) {
		if(size()!=h.size())return false;
		for(int i=0;i<size();i++)if(h[i]!=num[i])return false;
		return true;
	}
};
hll operator+(hll a,hll b) {
	if(a.size()<b.size())swap(a,b);
	for(int i=0;i<b.size();i++)a[i]+=b[i];
	a.up();
	return a;
}
hll operator-(hll a,hll b) {
	for(int i=0;i<b.size();i++)a[i]-=b[i];
	a.down();
	return a;
}
hll operator*(hll a,hll b) {
	if(a==0||b==0)return 0;
	hll back;
	back.clear();
	if(a.size()<b.size())swap(a,b);
	for(int i=0;i<a.size();i++) {
		for(int j=0;j<b.size();j++) {
			if(i+j>=back.size())back.push_back(0);
			back[i+j]+=a[i]*b[j];
		}
	}
	back.up();
	return back;
}
void operator+=(hll &a,hll b) {a=a+b;}
void operator-=(hll &a,hll b) {a=a-b;}
hll dp[N][N],fac[N],C[N][N];
int n,k,a[N],b[N];
int main() {
	fac[0]=1;
	for(int i=1;i<=200;i++)fac[i]=fac[i-1]*i;
	C[0][0]=1;
	for(int i=1;i<=200;i++) {
		C[i][0]=C[i][i]=1;
		for(int j=1;j<i;j++) {
			C[i][j]=C[i-1][j-1]+C[i-1][j];
		}
	}
	cin>>n>>k;
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<=n;i++)cin>>b[i];
	sort(a+1,a+n+1);
	sort(b+1,b+n+1);
	int l=0;
	dp[0][0]=1;
	for(int i=1;i<=n;i++) {
		while(l+1<=n&&b[l+1]<=a[i])l++;
		for(int j=0;j<=n;j++) {
			if(j!=0)
			dp[i][j]+=dp[i-1][j-1]*max(l-j+1,0)+dp[i-1][j];
			else
			dp[i][j]=dp[i-1][j];
		}
	}
	if(n==k) {
		fac[n].out();
		return 0;
	}
	hll ans;
	for(int i=n-k;i<=n;i+=2)ans+=dp[n][i]*fac[n-i]*C[i-1][n-k-1];
	for(int i=n-k+1;i<=n;i+=2)ans-=dp[n][i]*fac[n-i]*C[i-1][n-k-1];
	ans.out();
}
```
::::
