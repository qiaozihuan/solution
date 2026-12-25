upd.2026.11.18 代码贴错了…

---

::::info[AI 写的交互库]
需要先下载题目附件，将三个程序放在同一目录下。
```python
# run.py
# 用法: python run.py <targetX> <targetY>
# 例如: python run.py 100 200

import subprocess
import sys
import threading

# ====== 从命令行读取神庙坐标 ======
if len(sys.argv) != 3:
    print("用法: python run.py <targetX> <targetY>")
    print("例如: python run.py 100 200")
    sys.exit(1)

try:
    TX = int(sys.argv[1])
    TY = int(sys.argv[2])
except ValueError:
    print("错误: targetX 和 targetY 必须是整数")
    sys.exit(1)

# ====== 其他配置 ======
SOLVER = r".\solver.exe"    # 你的 C++ 程序路径
INTERACTOR = ["python", "interactor.py", str(TX), str(TY)]
VERBOSE = True              # 是否打印每步交互过程
# =====================

print(f"=== 开始测试: 神庙坐标 = ({TX}, {TY}) ===", file=sys.stderr)

solver = subprocess.Popen(
    [SOLVER],
    stdin=subprocess.PIPE,
    stdout=subprocess.PIPE,
    stderr=subprocess.PIPE,
    text=True,
    bufsize=1,
    encoding="utf-8",
)

interactor = subprocess.Popen(
    INTERACTOR,
    stdin=subprocess.PIPE,
    stdout=subprocess.PIPE,
    stderr=subprocess.PIPE,
    text=True,
    bufsize=1,
    encoding="utf-8",
)


def forward(src, dst, tag):
    """把 src 的每一行转发到 dst，同时可选打印"""
    for line in src:
        if VERBOSE:
            sys.stderr.write(f"{tag} {line}")
            sys.stderr.flush()
        try:
            dst.write(line)
            dst.flush()
        except BrokenPipeError:
            break
    try:
        dst.close()
    except Exception:
        pass


# 两个方向各开一个线程，避免互相阻塞
t1 = threading.Thread(target=forward,
                      args=(solver.stdout, interactor.stdin, "[solver -> interactor]"))
t2 = threading.Thread(target=forward,
                      args=(interactor.stdout, solver.stdin, "[interactor -> solver]"))
t1.start()
t2.start()
t1.join()
t2.join()

solver.wait()
interactor.wait()
print(f"=== 交互结束 (神庙 {TX}, {TY}) ===", file=sys.stderr)
```
::::

---

首先先找到神庙的坐标 $(ex,ey)$，记当前位置为 $(sx,sy)$，约定东为 $x$ 正半轴，南为 $y$ 负半轴，西为 $x$ 负半轴，北为 $y$ 正半轴，第 $i$ 次询问曼哈顿距离为 $d_i$。令 $N=\max(|ex|,|ey|)$

构造几个基本操作：
1. `FRRRLRRR` 向右转，位置不变。
2. `RRRRLRRR` 向后转，位置不变。
3. `LRRRRLLL` 朝向不变，向右移动 $4$ 个单位。
4. `RLLLLRRR` 朝向不变，向左移动 $4$ 个单位。

构造的思路为这些操作的初始速度与位移无关，找到位移尽可能小与转向的基础操作作为生成元。

---

先找神庙的横坐标，先往前走两次（初始朝向东面）。
1. 若 $d_1-d_2=2$，则 $ex \ge 3$，一直往前走直到 $d_{k-1}-d_k \not = k$，则 $sx-k \le ex < sx$，$ex=sx-\dfrac{k-d_{k-1}+d_k}{2}$；
2. 若 $d_1 < d_2$，则 $ex \le 1$，向后转，向前走两次。若 $d_k-d_{k-1} \not = k$，则 $ex=sx+\dfrac{k-d_{k-1}+d_k}{2}$；否则一直往前走，直到 $d_{k-1}-d_k \not = k$，则 $ex=sx+\dfrac{k-d_{k-1}+d_k}{2}$。
3. $ex=2$。

图画的有点草

![](https://cdn.luogu.com.cn/upload/image_hosting/jh8k3ivp.webp)

再找神庙的纵坐标，先将朝向转向北，仿照找横坐标的过程可以得到 $ey$。

最坏情况是 $(ex=N,ey=N)$，$\dfrac{t(v_0+v_0+t-1)}{2}=N$，预计这部分操作次数为 $O(\sqrt N)$。

---

已知 $(ex,ey)$ 后，根据基础操作，可知当 $sx \equiv ex \pmod 4,sy \equiv ey \pmod 4$ 时，可以走到神庙，需要构造一种操作使 $sx \bmod 4$ 发生改变而 $sy \bmod 4$ 不变，得到操作 `FFRFRRLRFRFRRF` 为左前移动 $4$ 个单位，向后移动 $15$ 个单位，最终朝向后方，在模 $4$ 意义下为向前移动 $1$ 个单位。

确定 $(ex,ey)$ 后，此时 $|sx-ex| \le \sqrt N,|sy-ey| \le 2\sqrt N$，预计这部分操作次数为 $O(\sqrt N)$。

---

实现时细节较多。

::::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
int sx,sy,ex,ey,cx,cnt;
inline int ask(int x){
	if(!x) cout<<"? F"<<endl;
	else if(x==1) cout<<"? R"<<endl,cx=(cx+1)%4;
	else cout<<"? L"<<endl,cx=(cx+3)%4;
	cin>>x;
	cnt++;
	if(!cx) sx+=cnt;
	else if(cx==1) sy-=cnt;
	else if(cx==2) sx-=cnt;
	else sy+=cnt;
	if(!x) exit(0);
	return x;
}
inline void show(const string &s){
	int x;
	for(auto i:s){
		cout<<"? "<<i<<endl,cin>>x,cnt++;
		if(i=='L') cx=(cx+3)%4;
		else if(i=='R') cx=(cx+1)%4;
		if(!cx) sx+=cnt;
		else if(cx==1) sy-=cnt;
		else if(cx==2) sx-=cnt;
		else sy+=cnt;
		if(!x) exit(0);
	}
}
inline void opt(int op,int x){
	if(op==1&&!x) show("FRRRLRRR");
	else if(op==3) show("RRRRLRRR");
	else if(op==1&&x==4) show("LRRRRLLL");
	else if(!op&&x==4) show("RLLLLRRR");
	else show("FFRFRRLRFRFRRFRRRRLRRR");
}
signed main(){
	int x1=ask(0),x2=ask(0);
	if(x1-x2!=cnt){
		if(x1<x2){
			x1=ask(1);
			x2=ask(1);
			if(x1-x2!=cnt) ex=(cnt-x1+x2)/2+sx;
			else{
				for(;x1-x2==cnt;){
					x1=x2;
					x2=ask(0);
				}
				ex=(cnt-x1+x2)/2+sx;
			}
		}
		else ex=2;
	}
	else{
		for(;x1-x2==cnt;){
			x1=x2;
			x2=ask(0);
		}
		ex=sx-(cnt-x1+x2)/2;
	}
	for(;cx;) opt(1,0);
	x1=ask(-1);
	x2=ask(0);
	if(x1-x2!=cnt){
		if(x1<x2){
			x1=ask(-1);
			x2=ask(-1);
			if(x1-x2!=cnt) ey=(cnt-x1+x2)/2+sy;
			else{
				for(;x1-x2==cnt;){
					x1=x2;
					x2=ask(0);
				}
				ey=(cnt-x1+x2)/2+sy;
			}
		}
		else ey=sy+(cnt-x1+x2)/2;
	}
	else{
		for(;x1-x2==cnt;){
			x1=x2;
			x2=ask(0);
		}
		ey=sy-(cnt-x1+x2)/2;
	}
	if(sx<ex){
		if((ex-sx)%4){
			for(;cx;) opt(1,0);
			for(int i=1,lim=(ex-sx)%4;i<=lim;i++) opt(2,0);
		}
	}
	else if(sx>ex){
		if((sx-ex)%4){
			for(;cx!=2;) opt(1,0);
			for(int i=1,lim=(sx-ex)%4;i<=lim;i++) opt(2,0);
		}
	}
	if(sy<ey){
		if((ey-sy)%4){
			for(;cx!=3;) opt(1,0);
			for(int i=1,lim=(ey-sy)%4;i<=lim;i++) opt(2,0);
		}
	}
	else if(sy>ey){
		if((sy-ey)%4){
			for(;cx!=1;) opt(1,0);
			for(int i=1,lim=(sy-ey)%4;i<=lim;i++) opt(2,0);
		}
	}
	if(sx<ex){
		for(;cx!=1;) opt(1,0);
		for(int i=1,lim=(ex-sx)/4;i<=lim;i++) opt(0,4);
	}
	else if(sx>ex){
		for(;cx!=3;) opt(1,0);
		for(int i=1,lim=(sx-ex)/4;i<=lim;i++) opt(0,4);
	}
	if(sy<ey){
		for(;cx;) opt(1,0);
		for(int i=1,lim=(ey-sy)/4;i<=lim;i++) opt(0,4);
	}
	else if(sy>ey){
		for(;cx!=2;) opt(1,0);
		for(int i=1,lim=(sy-ey)/4;i<=lim;i++) opt(0,4);
	}
	return 0;
}
```
::::
