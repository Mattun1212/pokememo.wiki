

FirstViewController.swift

***

```swift: FirstViewController.swift

//
//  FirstViewController.swift
//  ぽけメモ2
//
//  Created by マツシタ コウタロウ on 2015/12/03.
//  Copyright © 2015年 マツシタ コウタロウ. All rights reserved.
//

/*
    - memoに遷移して戻ってくるとsection内が空っぽになる → recieveIndex に値が入ってない
 
 
 
 */




import UIKit






/*
 データを扱いやすくするクラスを作ったよー
    
 - 今まで: UserDelaultに配列をそれぞれ保存してた
 - これから: PartyInfo というクラスでひとまとまりにしながら保存していく
 
 メリット→userDefalutのキーの数が一気に減る
        変数名.pokemonNameArray って感じで扱えるようになる
 
    -PartyInfo:
 
 */

//MARK: - NewClass


///Partyのデータが入るクラス
class PartyInfo{
    var pokemonNameArray:[[String]]!
    var pokemonContentArray:[[String]]!
    
    var partyTitleArray:[String]!
    var partyContentArray:[String]!
    
    init() {
        self.pokemonNameArray = [[String]]()
        self.pokemonContentArray = [[String]]()
        self.partyTitleArray = [String]()
        self.partyContentArray = [String]()
    }
    
    
    func testOfDataSave(){
        self.pokemonNameArray = [
            ["ピカチュウ","カビゴン","コイキング"],
            ["犬","猿","キジ"]
        ]
        self.pokemonContentArray = [
            ["ネズミ","",""]
        ]
        
        self.partyTitleArray = ["まっつん", "桃太郎"]
        self.partyContentArray = ["強い","鬼"]
    }
}


///UserDefalutsを扱いやすくするクラス。
class SaveClass {
    
    var keyOfUserDefault:String?
    
    init(recieveIndex:Int){
        var formatName:String?
        
        switch recieveIndex {
        case 0:
            formatName = "SingleArray"
        case 1:
            formatName = "DoubleArray"
        case 2:
            formatName = "TripleArray"
        default:
            break
        }
        
        self.keyOfUserDefault = formatName
        
    }
    
    func getPartyInfo() -> PartyInfo {
        if UserDefaults.standard.object(forKey: self.keyOfUserDefault!) != nil{
            return UserDefaults.standard.object(forKey: self.keyOfUserDefault!) as! PartyInfo
        }else{
            var newParty = PartyInfo()
            return newParty
        }
    }
    
    func savePartyInfo(partyInfo:PartyInfo) {
        UserDefaults.standard.set(partyInfo, forKey: keyOfUserDefault!)
    }

}



/*++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*/



//MARK: - FirstViewController

class FirstViewController: UIViewController, UITableViewDelegate, UITableViewDataSource,InputTextTableCellDelegate {
    
    @IBOutlet weak var tableView: UITableView!{
        didSet{
            tableView.delegate = self
            tableView.dataSource = self
        }
    }
    
    var recieveIndex:Int?
    
    //cellの設定
    fileprivate let RootCellIdentifier = "RootCellIdentifier"
    fileprivate let SubCellIdentifier = "SubCellIdentifier"
    fileprivate let extendedSections = NSMutableIndexSet()
    
    
    //userDafaultのデータ扱うクラス
    var saveData:SaveClass!
    var partyInfo:PartyInfo!
    
    //表示を変更するsectionのrowの数
    var rowNum:Int!
    
    //タップされたcellの行数
    var tappedCellIndex:Int!
    
    
    ///MARK: - <Normal>
    
    ///初めて画面を表示する時に呼ばれるクラス
    override func viewDidLoad() {
        super.viewDidLoad()
        
        //editButtonItemを左に置くとnavigationで戻れなくなるよー
//        navigationItem.leftBarButtonItem = editButtonItem
        
        self.tableView.register(TableViewRootCell.self, forCellReuseIdentifier: RootCellIdentifier)
        self.tableView.register(UITableViewCell.self, forCellReuseIdentifier: SubCellIdentifier)
        self.tableView.contentInset = UIEdgeInsetsMake(20, 0, 0, 0)
        
        
        let userDefault = UserDefaults.standard
        //下2行の意味は？
        let appDomain:String = Bundle.main.bundleIdentifier!
        UserDefaults.standard.removePersistentDomain(forName: appDomain)
        
    }
    
    
    ///画面を表示するたびに呼ばれるクラス
    override func viewWillAppear(_ animated: Bool) {
        //扱う分類の設定 0:Single, 1:Double, 2:Triple
        saveData = SaveClass(recieveIndex: recieveIndex!)
        
        //保存してるpartyの情報を取得
        partyInfo = saveData.getPartyInfo()
        print("partyInfo::\(partyInfo)")
        //データを一時的に代入するテスト関数
        partyInfo.testOfDataSave()
       
    }
    
    
    //segueでの画面遷移前に呼ぶ
    override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
        // 次の画面に値を渡したい場合はここに書く
        let memoViewController = segue.destination as! MemoViewController
        // ここに値渡しのコード
        memoViewController.selectedIndex = tappedCellIndex
        memoViewController.saveIndex = recieveIndex
        
    }
    
    
    //ボタンをタップしたら
    @IBAction func addMemo() {
        //残ってる値のリセット
        tappedCellIndex = nil
        self.performSegue(withIdentifier: "toMemo", sender: nil)
        
    }
    
    
    
    
    ///MARK: - <UITableViewDataSource>
    
    ///section数
    func numberOfSections(in tableView: UITableView) -> Int {
        
        //セクション数を返す, partyTitleの個数分だけのセクションを用意する
        print("partyInfo.partyTitleArray.count:\(partyInfo.partyTitleArray.count)")
        return partyInfo.partyTitleArray.count
    }
    
    ///section内のRowsの数
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        
        /*セクション
         true  -> numberOfRowInSection↑のrow数にする
         false -> 1にする(セクション名のところのみ)
         */
        //section名を入れる部分を追加するため+1
        rowNum = partyInfo.pokemonNameArray[section].count + 1
        
        return isSectionExtended(section) ? rowNum : 1
    }
    
    
    ///Row内のcellの設定
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        
        /*
         ↓参考で確認しよう
         isRoot:Bool型
         indexPath.row が 0      -> true
         それ以外 -> false
         rowの数が0か否かを確認してる。
         */
        let isRoot = indexPath.row == 0
        
        
        /*
         identifier:String型
         isRoot(セクション内のrowの数)に応じてcellを変更する
         true  -> RootCellIdentifier
         false -> SubCellIdentifier
         */
        let identifier = isRoot ? RootCellIdentifier : SubCellIdentifier
        
        /*
         上で取得したcellの名前に応じて変更するcellを設定する
         */
        let cell = tableView.dequeueReusableCell(withIdentifier: identifier, for: indexPath)
        
        /*
         ここからcellの設定
         isRootに応じて変える
         */
        if isRoot {
            //上のcellのアンラップ。nil判定。if cell != nil と同じ
            if let cell = cell as? TableViewRootCell {
                
                //↓cellの内容設定
                //partyTitleArray[indexPath.section]でデータを取得
                cell.label.text = partyInfo.partyTitleArray[indexPath.section]
                //"Section \(indexPath.section)"
                cell.backgroundColor = UIColor(white: CGFloat(0.5 - 0.5 * Double(indexPath.section) / Double(tableView.numberOfSections)), alpha: 1.0)
                cell.label.textColor = UIColor.white
                
                //cellの種類に応じて内容変更。中身みて見よう。
                cell.extended = isSectionExtended(indexPath.section)
            }
        } else {
            //indexPath.rowから1引いてやらないと行数が配列の個数超えるので気をつける
            cell.textLabel?.text = partyInfo.pokemonNameArray[indexPath.section][indexPath.row-1]
            
        }
        return cell
    }
    
    ///MARK: - <UITableViewDelegate>
    
    ///cellの高さ
    func tableView(_ tableView: UITableView, heightForRowAt indexPath: IndexPath) -> CGFloat {
        
        
        let isRoot = indexPath.row == 0
        if isRoot {
            return isSectionExtended(indexPath.section) ? 30 : 60
        } else {
            return 44
        }
    }
    
    ///cellがタップされたら
    func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        
        
        tableView.deselectRow(at: indexPath, animated: true)
        let isRoot = indexPath.row == 0
        if isRoot {
            didSelectRootCell(indexPath.section)
        }
    }
    
    
    ///MARK: - TableviewCustom
    
    
    ///cellがタップされた時に呼ばれるメソッド
    fileprivate func didSelectRootCell(_ section: NSInteger) {
        var extended = isSectionExtended(section)
        extended = !extended
        if extended {
            extendedSections.add(section)
        } else {
            extendedSections.remove(section)
        }
        
        let numOfRows:Int = rowNum!
        var paths = [IndexPath]()
        for i in 1..<numOfRows {
            paths.append(IndexPath(row: i, section: section))
        }
//                tableView.reloadData()
//                tableView.reloadSections(NSIndexSet(index: section) as IndexSet, with: .automatic)

        tableView.beginUpdates()
        if extended {
            tableView.insertRows(at: paths, with: .automatic)
        } else {
            tableView.deleteRows(at: paths, with: .automatic)
        }
        tableView.endUpdates()
        
        UIView.animate(withDuration: 0.3, animations: { () -> Void in
            if let cell = self.tableView.cellForRow(at: IndexPath(row: 0, section: section)) as? TableViewRootCell {
                cell.extended = extended
            }
        })
    }
    
    ///Sectionが拡大してるかどうかの判定
    fileprivate func isSectionExtended(_ section: NSInteger) -> Bool {
        /*
         拡大してない -> false
         拡大してる   -> true
         */
        return extendedSections.contains(section)
    }
    
    
    
    ///MARK: - InputTextTableCellDelegate
    
    
    func textFieldDidEndEditing(_ cell: InputTextTableCell, value: NSString) {
        let path = tableView.indexPathForRow(at: cell.convert(cell.bounds.origin, to: tableView))
        NSLog("row = %d, value = %@", path!.row, value)

    }



}






```