[题目传送门](https://www.luogu.com.cn/problem/P14340)
## 题目大意
每个人有两个值 $a_i$ 和 $b_i$，每次查询查 $a_i \ge x$ 且 $b_i \ge y$ 且 $a_i + b_i \ge z$ 的个数。

## 主要思路
我们可以想到三维偏序，每个学生的第一维是 $a_i$，第二维是 $b_i$，第三维是 $a_i + b_i$。

所以先离散化，之后进行 cdq 分治，不会的请跳转[三维偏序模板](https://www.luogu.com.cn/problem/P3810)。注意与模板不同的是排序时从大到小排序。另外本题其实不用去重，只需要排序时让修改在查询前面即可。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

struct node{
	int a,b,c,type,id;
}q[1000010];

int n,Q,t[1000010],ans[100010],qlen,mpcnt,a[1000010];

unordered_map<int,int> mp;

int read(){
	int k = 0,f = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		if(c == '-'){
			f = -1;
		}
		c = getchar();
	}
	while('0' <= c && c <= '9'){
		k = k * 10 + c - '0';
		c = getchar();
	}
	return k * f;
}

void print(int x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9){
		print(x / 10);
	}
	putchar(x % 10 + '0');
}

int lowbit(int x){
	return x & -x;
}

void add(int x,int k){
	for(;x <= mpcnt;x += lowbit(x)){
		t[x] += k;
	}
}

int query(int x){
	int sum = 0;
	for(;x > 0;x -= lowbit(x)){
		sum += t[x];
	}
	return sum;
}

bool cmp(node n1,node n2){
	if(n1.a == n2.a){
		if(n1.b == n2.b){
			if(n1.c == n2.c){
				return n1.type < n2.type;
			}
			return n1.c > n2.c;
		}
		return n1.b > n2.b;
	}
	return n1.a > n2.a;
}

void CDQ(int l,int r){
	if(l >= r){
		return;
	}
	int mid = (l + r) >> 1;
	CDQ(l,mid);
	CDQ(mid + 1,r);
	vector<node> v;
	int i1 = l,i2 = mid + 1;
	while(i1 <= mid || i2 <= r){
		if(i1 > mid || (i2 <= r && q[i2].b > q[i1].b)){
			if(q[i2].type){
				ans[q[i2].id] += query(mpcnt) - query(q[i2].c - 1 );
			}
			v.push_back(q[i2]);
			i2++;
		}else{
			if(!q[i1].type){
				add(q[i1].c,1);
			}
			v.push_back(q[i1]);
			i1++;
		}
	}
	i1 = l,i2 = mid + 1;
	while(i1 <= mid || i2 <= r){
		if(i1 > mid || (i2 <= r && q[i2].b < q[i1].b)){
			i2++;
		}else{
			if(!q[i1].type){
				add(q[i1].c,-1);
			}
			i1++;
		}
	}
	for(int i = 0;i < v.size();i++){
		q[i + l] = v[i];
	}
//	cout << "CDQ: " << l << " " << r << endl;
//	cout << query(mpcnt) << endl;
//	for(int i = 1;i <= qlen;i++){
//		cout << i << ": " << q[i].a << " " << q[i].b << " " << q[i].c << " " << q[i].id << " " << q[i].type << endl;
//	}
//	for(int i = 1;i <= Q;i++){
//		cout << ans[i] << " ";
//	}
//	cout << endl;
}

signed main(){
	n = read(),Q = read();
	
	for(int i = 1;i <= n;i++){
		q[i].a = read(),q[i].b = read();
		q[i].c = q[i].a + q[i].b;
		qlen++;
	}
	
	for(int i = 1;i <= Q;i++){
		qlen++;
		q[qlen].a = read(),q[qlen].b = read(),q[qlen].c = read();
		q[qlen].type = 1,q[qlen].id = i;
	}
	
	for(int i = 1;i <= qlen;i++){
		a[i * 3 - 2] = q[i].a;
		a[i * 3 - 1] = q[i].b;
		a[i * 3] = q[i].c;
	}
	
	sort(a + 1,a + 1 + 3 * qlen);
	
	for(int i = 1;i <= 3 * qlen;i++){
		if(!mp[a[i]]){
			mp[a[i]] = ++mpcnt;
		}
	}
	
	for(int i = 1;i <= qlen;i++){
		q[i].a = mp[q[i].a];
		q[i].b = mp[q[i].b];
		q[i].c = mp[q[i].c];
	}
	
	sort(q + 1,q + 1 + qlen,cmp);
	
//	for(int i = 2;i <= qlen;i++){
//		if(q[i].a == q[i - 1].a && q[i].b == q[i - 1].b && q[i].c == q[i - 1].c && q[i].type == q[i - 1].type && q[i].type == 1){
//			cout << "~\n";
//			return 0;
//		}
//	}
	
	CDQ(1,qlen);
	
	for(int i = 1;i <= Q;i++){
		cout << ans[i] << endl;
	}

	return 0;
}
```
