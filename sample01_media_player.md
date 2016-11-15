[MainActivity.java - onCreate]

        // 音楽準備
        mPlayer = MediaPlayer.create(this, R.raw.music1);

        // ボタンクリック時
        Button btn = (Button) findViewById(R.id.button);
        btn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Button btn = (Button)v;
                 btn.setText("こんにちは");

                // 音楽再生
                mPlayer.start();
            }
        });
