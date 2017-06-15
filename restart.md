```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.SceneManagement;

public class restart : MonoBehaviour {

	private Button RestartGameButton;

	// Use this for initialization
	void Start () {

		RestartGameButton = GetComponent<Button> ();
		RestartGameButton.onClick.AddListener (Restart);

	}

	void Restart () {
		Debug.Log ("test");
		SceneManager.LoadScene ("Scene1");
	}
	
	// Update is called once per frame
	void Update () {

	
	}
}

```