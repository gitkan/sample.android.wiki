[MainActivity.java - クラス内]

    @Override
    protected void onPause() {
        super.onPause();
        mPlayer.pause();
        Log.d("TAG", "onPauseが実行されました");
    }

    @Override
    protected void onRestart() {
        super.onRestart();
        Log.d("TAG", "onPauseが実行されました");
    }

    @Override
    protected void onStop() {
        super.onStop();
        Log.d("TAG", "onStopが実行されました");
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        Log.d("TAG", "onDestroyが実行されました");
    }

    @Override
    protected void onStart() {
        super.onStart();
        Log.d("TAG", "onStartが実行されました");
    }

    @Override
    protected void onResume() {
        super.onResume();
        Log.d("TAG", "onResumeが実行されました");
    }
