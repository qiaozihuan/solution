# luogu P4483

注意到，这道题可以用分段打表解决。

还不会分段打表的童鞋走这边[魔法指纹](https://www.luogu.com.cn/problem/P1822)。

## 简单分析

仔细读题发现，这道题的数据范围大的吓人：$2\times 10^9$！！！

但是如果用暴力算法先跑一遍，就会发现 $[1,2\times 10^9]$ 范围内符合条件的时间组合数量只有 $127034$ 个，这么看来就简单多了。

:::info[暴力代码]
```
#include<bits/stdc++.h>
#define hh first
#define mm second
using namespace std;
const double eps=1e-12;

typedef pair<int,int> TIME; // 用来存储时间 

TIME ct1={0,1}, ct2={0,1}, ct3={0,0}; // 初始时间 

bool add();
bool check(TIME t1, TIME t2, TIME t3);

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);	
	
	int cnt=0;
	
	while(true){ // 穷举所有时间组合 
		if(!add()){ // 不能省略，找到一个满足条件的时间组合后，要尝试下一个，如果删去就会卡在第一个符合条件的时间组合上 
			// 如果时间已经超出了 [23:59 23:59 23:59] 直接结束运行 
			goto gt;
		}
		while(!check(ct1,ct2,ct3)){ // 只要时间组合不符合题目要求就判断下一个，直到符合 
			if(!add()){
				goto gt;
			}
		}
		cnt++;
	}
	
	gt:
	cout << cnt << '\n';
	
	return 0;
}

bool add(){
	// 将时间累加 ：[00:01 00:01 00:01] -> [00:01 00:01 00:02] ...
	ct3.mm++;
	if(ct3.mm>59){
		ct3.mm=1;
		ct3.hh++;
		if(ct3.hh>23){
			ct3.hh=0;
			ct2.mm++;
			if(ct2.mm>59){
				ct2.mm=1;
				ct2.hh++;
				if(ct2.hh>23){
					ct2.hh=0;
					ct1.mm++;
					if(ct1.mm>59){
						ct1.mm=1;
						ct1.hh++;
						if(ct1.hh>23){
							return false; // 如果时间超出了 [23:59 23:59 23:59] return false 
						}
					}
				}
			}
		}
	}
	return true; // 只要这个时间组合是可以存在的 return true 
}

bool check(TIME t1, TIME t2, TIME t3){
	// 判断是否满足题目要求 
	int h=t1.hh+t2.hh+t3.hh, m=t1.mm+t2.mm+t3.mm;
	if(m>=60){
		h+=m/60;
		m%=60;
	}
	if(h<24 && m!=0){
		// 这里用eps防止double精度误差干扰 
		if(fabs((1.0*h/m)-(1.0*t1.hh/t1.mm+1.0*t2.hh/t2.mm+1.0*t3.hh/t3.mm))<eps) return true;
		else return false;
	}
	return false;
}
```
:::

## 分段打表

既然已经知道这道题的实际数据范围只到 $127034$，那这道题就只是个纸老虎了。

对于正常打表，我们会使用一个数组来记录每个问题所对应的答案，但这题 $1\times 10^5$ 的数据范围明显不允许这么干（代码过长），所以我们要使用一种叫做**分段打表**的技巧。

**注意**：分段打表要求答案具有可递推性，举个例子，给你 $f_{100}$，你就要能根据 $f_{100}$ 推出 $f_{101}$，即能根据任意位置的一个答案继续向后推导。

### 1：确认范围

确认可以试用分段打表后，根据数据范围选择大概的段落长度，比如这个题，我们可以取 $1000$ 为一段的长度，意味着在 $[1,1000]$ 范围内选择一个数，让他代表整个区间，一般选最后一个数对应的答案。

### 2：暴力打表

然后这道题就被拆解成了打一个有 $127$ 个数的表，在另一个代码中把表暴力打出来，把结果粘贴到提交代码中即可。

:::info[暴力打表]
```
#include<bits/stdc++.h>
#define hh first
#define mm second
using namespace std;
const int MAXN=130;
const int Max=127034;

const int st=1e3;
const double eps=1e-12;

typedef pair<int,int> TIME; // 用来存储时间 
struct THREET{ // 用来存储合法的时间组合 
	TIME t1, t2, t3;
};

THREET dic[MAXN];
TIME ct1={0,1}, ct2={0,1}, ct3={0,0};

void solve();
void print();
void add();
bool check(TIME t1, TIME t2, TIME t3);

int main(){
	freopen("xxx.out","w",stdout);
	
	solve(); // 打表 
	print(); // 输出 
	
	return 0;
}

void solve(){
	int End=127000, cnt=0;
	THREET cur;
	for(int i=1 ; i<=End ; i+=st){
		for(int j=i ; j<i+st ; j++){
			add();
			while(!check(ct1,ct2,ct3)){
				add();
			}
			cur={ct1,ct2,ct3};
		}
		dic[++cnt]=cur;
	}
	return ;
}

void print(){
	for(int i=0 ; i<=127 ; i++){
		printf("{{%d,%d},{%d,%d},{%d,%d}},",dic[i].t1.hh,dic[i].t1.mm,dic[i].t2.hh,dic[i].t2.mm,dic[i].t3.hh,dic[i].t3.mm);
	}
	return ;
}

void add(){
	ct3.mm++;
	if(ct3.mm>59){
		ct3.mm=1;
		ct3.hh++;
		if(ct3.hh>23){
			ct3.hh=0;
			ct2.mm++;
			if(ct2.mm>59){
				ct2.mm=1;
				ct2.hh++;
				if(ct2.hh>23){
					ct2.hh=0;
					ct1.mm++;
					if(ct1.mm>59){
						ct1.mm=1;
						ct1.hh++;
//						if(ct1.hh>23){
//							return ;  因为打表就到1e5而总数大于1e5所以不会越界(在越界之前就循环已经停止了) 
//						}
					}
				}
			}
		}
	}
	return ;
}

bool check(TIME t1, TIME t2, TIME t3){
	int h=t1.hh+t2.hh+t3.hh, m=t1.mm+t2.mm+t3.mm;
	if(m>=60){
		h+=m/60;
		m%=60;
	}
	if(h<24 && m!=0){
		if(fabs((1.0*h/m)-(1.0*t1.hh/t1.mm+1.0*t2.hh/t2.mm+1.0*t3.hh/t3.mm))<eps) return true;
		else return false;
	}
	return false;
}
```
:::

### 3：得到答案

得到表后，我们就进一步地将题目拆解，这时候只需要最后进行一个小暴力收尾即可。

例如我们要求出第 $1078$ 小的时间组合，可以直接在表中查找第 $1000$ 小的答案（即 $dic_1$），然后暴力查找 $78$ 次，就能找到第 $1078$ 小的答案啦！

:::info[AC 代码]
```
#include<bits/stdc++.h>
#define hh first
#define mm second
using namespace std;
const int MAXN=130;
const int Max=127034;

const int st=1e3;
const double eps=1e-12;

typedef pair<int,int> TIME; // 用来存储时间 
struct THREET{ // 用来存储合法的时间组合 
	TIME t1, t2, t3;
};

int K;
THREET dic[MAXN]={}; // 这里是打出来的表，直接复制到花括号里，碍于篇幅就不展示了 
TIME ct1={0,1}, ct2={0,1}, ct3={0,0};

void add();
bool check(TIME t1, TIME t2, TIME t3);

int main(){
	cin >> K;
	
	if(K>Max){
		// 总共只有 127034 个，若 K>127034 直接输出 -1 
		printf("-1\n");
	}
	else {
		int pos=K/st, sta=K/st*st;
		THREET ans;
		ct1=dic[pos].t1; ct2=dic[pos].t2; ct3=dic[pos].t3;
		for(int i=sta+1 ; i<=K ; i++){
			add(); // 不能省略，找到一个满足条件的时间组合后，要尝试下一个，如果删去就会卡在第一个符合条件的时间组合上 
			while(!check(ct1,ct2,ct3)){
				add();
			}
		}
		ans={ct1,ct2,ct3};
		printf("%02d:%02d %02d:%02d %02d:%02d\n",ans.t1.hh,ans.t1.mm,ans.t2.hh,ans.t2.mm,ans.t3.hh,ans.t3.mm);
	}
	
	return 0;
}

void add(){
	ct3.mm++;
	if(ct3.mm>59){
		ct3.mm=1;
		ct3.hh++;
		if(ct3.hh>23){
			ct3.hh=0;
			ct2.mm++;
			if(ct2.mm>59){
				ct2.mm=1;
				ct2.hh++;
				if(ct2.hh>23){
					ct2.hh=0;
					ct1.mm++;
					if(ct1.mm>59){
						ct1.mm=1;
						ct1.hh++;
//						if(ct1.hh>23){
//							return ;  因为打表就到1e5而总数大于1e5所以不会越界(在越界之前就循环已经停止了) 
//						}
					}
				}
			}
		}
	}
	return ;
}

bool check(TIME t1, TIME t2, TIME t3){
	int h=t1.hh+t2.hh+t3.hh, m=t1.mm+t2.mm+t3.mm;
	if(m>=60){
		h+=m/60;
		m%=60;
	}
	if(h<24 && m!=0){
		if(fabs((1.0*h/m)-(1.0*t1.hh/t1.mm+1.0*t2.hh/t2.mm+1.0*t3.hh/t3.mm))<eps) return true;
		else return false;
	}
	return false;
}
```
:::
