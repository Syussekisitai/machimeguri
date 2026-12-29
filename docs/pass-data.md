データの受け渡し方	
・画面 → Controller → Service → Repository → DBの順にデータを受け渡す	
・Controllerには原則として業務ロジックを記述せず、処理はServiceに任せる	
・画面への表示には、必要に応じてDTOを使用する	
・データベースへのアクセスはRepositoryを通して行う	
・ControllerからThymeleafへデータを渡す際はModelを使用する	
・フィールド名・データ型・必須条件は設計書に従って統一する	
