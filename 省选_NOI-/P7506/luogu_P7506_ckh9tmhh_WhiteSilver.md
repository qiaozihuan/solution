好玩的模拟。

### 思路：

拿一个结构体 $card$ 存牌，再建一个结构体 $player$ 存玩家。

```cpp
struct card{
	string name;
	int type,num;
}maxcard;
struct player{
	string name;
	vector<card> q;
}a[ri],maxplayer;
```

为方便表示，我们可以用编号表示牌的类型。

读入的时候处理一下，方便后面计算：

```cpp
card init(string s){
	card tmp={};
	tmp.name=s;
	if('A'<=s[0]&&s[0]<='E'&&s.size()<=3){//Normal 
		tmp.type=(s[0]-'A'+1);
		int num=0;
		for(int i=s.size()-1,j=0;i>=1;i--,j++){
			num+=pow(10,j)*(s[i]-'0');
		}
		tmp.num=num;
	}else if(s[0]=='P'){//Pass
		tmp.type=6;
        tmp.num=-1;
	}else if(s[0]=='T'){//Turn
		tmp.type=7;
        tmp.num=-1;
	}else{//Double
		tmp.type=8;
        tmp.num=-1;
	}
    return tmp;
}
```


接下来是出牌：

每轮游戏开始时，记得把上把的东西，例如上把被施加的效果，出牌的顺序，$p$ 什么的都初始化一下。

若没有被施加 double。

先考虑出普通牌，先考虑大小，这里是要尽可能大，有相等的再考虑优先级。出牌的优先级可以事先定义好。能打普通牌就打，打不出就看看能不能出解牌。注意解牌也有优先级。若没有解牌就必败了，有解牌就打出去，施加对应的效果。

若被施加 double。

先考虑打解牌，若有解牌就打出去。没有就考虑打两张普通牌，注意第一次出牌的优先级有变化，并且我们是要让 $p$ 尽可能小。第二次出牌的优先级又是原来的优先级。和前面的操作一样。

这里过程很长，想看实现的参考后面的完整代码。

摸牌就是把打出的一张牌用牌堆顶部的牌覆盖掉。

```cpp
a[pl].q[maxid]=heap.front();
heap.pop();
```

接下来是失败的情况：

若有人失败，把他的牌清空，即用三张新牌覆盖。然后开启下一轮。

```cpp
player lose(player p){
	cout<<p.name<<" lost the game."<<endl;
    for(int i=0;i<=2&&heap.size();i++){
    	p.q[i]=heap.front();
    	heap.pop();
	}
	return p;
}
```


下面说说坑点：

1. 记得没事要清零，很容易挂。有那种奇奇怪怪的出牌方式，比如被施加 double，打出一张普通牌，摸到一张 double，然后再打出去。
2. 记得要手动向下取整，因为存在负数的情况。
3. 用完牌要摸牌，特别是被施加 double 的情况下，打出第一张牌后要先摸牌再打第二张。
4. $p$ 可能是负数，记得把记录最大值的变量都初始化为负无穷。
5. 优先级，这个东西卡我好几次。
6. 有人输了要退出当前回合。

### 实现：

别的题解实现都非常简单，我的实现没那么美观，仅供参考。

本题和大部分大模拟一样，思维难度很小，但调试过程非常难，每次错误都在几千行起步。

### 代码：

[放剪贴板。](https://www.luogu.me/paste/rxwcfa3i)
